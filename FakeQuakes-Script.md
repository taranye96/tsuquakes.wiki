Here are the steps to filling out and running the **mentawai.fq.py** script:

## External Files Needed:
**velocity model (.mod)**

** An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/avouac.mod

**fault model (.fault)**

** An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/nepal.fault

**rupture model (.rupt)**

** An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/nepal.rupt

**station info file (.gflist)**

** An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/gps.gflist

## Parameters to Set:
There are a lot of parameters, but not all of them need to be adjusted.  I am listing the ones that I had to change.  They are listed in the order they appear in the script.  
### Globals
-**home** is the path to the main directory where your FakeQuakes project folder will be initialized. There needs to be a '/' at the end of the path name.

-**project_name** is the name of the project folder that will be initialized.

-**run_name** is the base name of the runs that will be generated. i.e. run_name='run' generates runs with the names run.000000, run.000001, etc...
### Run-time parameters
-**ncpus** is the number of cpus used to run the code because it is parallelized. 

-**model_name** is the name of the velocity .mod file already created.

-**fault_name** is the name of the fault .fault file already created. 

-**distances_name** is the name of the distance matrix that will be created while running the code.  I named mine the name of my event 'Mentawai'. 

-**rupture_list** is the name of the file with the list of .rupt files generated.  It is usually called 'ruptures.list'.

-**UTM_zone** is the UTM time zone of the real event the synthetic are based off of. 

-**scaling_law** is the fault type of the event. Options are T, S, or N (thrust, strike-slip, normal). 
### Station Information
-**GF_list** is a file with the stations and their coordinates. 

-**G_name** is 

-**N_realizations** is the number of rupture scenarios you want to generate. 

-**Target_Mw** is the target magnitude you want the synthetics rupture scenarios to have. 
### Displacement and velocity waveform parameters
-**NFFT** and **dt** determine the length of the low-frequency waveforms.  NFFT x dt is the length of the waveform records in seconds.   My observed waveforms are about 8-8.5 minutes long, and I wanted my synthetics to match, so I set NFFT to 1024 and dt to 0.5.  However, most people generate shorter waveforms only a couple minutes long.
### High frequency waveform parameters
-**hf_dt** is the sampling rate of the high-frequency waveforms and **duration** is the length of them.  We want this number to be close to the length of the low-frequency waveforms so that they can be combined easily.  
### Match filter parameters
-**fcorner** is the corner frequency.  It's best to set this to a number just under 1.
### Rupture parameters
-**time_epi** is the time the actual event ruptured in UTCDateTime formate.

-**hypocenter** is the subfault in the finer .rupt file closest to USGS hypocenter of the actual event (lowest t_rupt in model)

-**mean_slip_name** is the path to the rupture .rupt file already created. 
## How to Run Script:
Near the top of the script, under "What do you want to do??" is a list of steps in the order they should be run.  If equal to 0, they won't run, and if equal to 1 they will run.
> I generated low-frequency displacement waveforms for GNSS stations and high-frequency acceleration waveforms for strong motion (SM) stations.  Because of this, I had 2 sub-project folders initialized: one called 'disp' and one called 'sm'.  Once both folders are initialized, I did steps 2-5 in the disp folder and steps 3-7 in the sm folder. 

1. **init=1** initializes the folder and subfolders that will be used for the rest of the steps.  
> After this step, the _.mod_, _.fault_, _.rupt_, and _GF_list_ files need to be placed in certain folders.  If home is the name of the project folder, _.mod_ should be placed in /home/structure/.  _.fault_ should be placed in /home/data/model_info/.  _.rupt_ should be placed in /home/forward_models/.  The _GF_list_ station info file should be placed in /home/data/station_info/.

2. **make_ruptures=1** generates the synthetic rupture scenarios. 
> Once this step has been run once, you can set **load_distances=1** for when you run this step again in the future.  To do this, you need to copy all the files from /home/data/distances/ and paste them in your new project's /data/distances/ directory.  This would be done between steps 1 and 2.  However, if any changes are made to the .fault or GF_list files, then **load_distances** should be set equal to 0 again.   

3. **make_GFs=1** creates the Green's functions.  
> Once this step has been run once, you can set **G_from_file=1** for when you run this step again in the future.  To do this, you need to copy all the files from /home/GF/matrices/ and paste them in your new project's /GF/matrices/ directory.  This would need to be done between steps 1 and 3.  However, if any changes are made to the .fault or GF_list files, then **G_from_file** should be set equal to 0 again. 

4. **make_synthetics=1** combines the instantaneous GFs with a slip-rate function so that we get how the slip on the fault evolved over time. 

5. **make_waveforms=1** makes the low-frequency waveforms.  
> If you are only generating low-frequency waveforms for a list of GNSS stations, for example, this would be the final step.  If you are also generating waveforms for sm stations, continue on to step 6, but FIRST do these things:
> * copy everything from /home/output/ruptures/ from the low-frequency project folder to /home/output/ruptures/ of the high-frequency project folder
> * copy everything from /home/structure/ from the low-frequency project folder to /home/structure/ of the high-frequency project folder  
> * copy over the ruptures.list from /disp/data/ to /sm/data/

6. **make_hf_waveforms=1** makes the high-frequency waveforms. 

7. **match_filter=1** combines the low-frequency and high-frequency waveforms to create the final waveforms.

## Varying Parameters:
The parameters varied for this tsunami earthquake research were stress drop, rise time, and rupture velocity.  
### Stress Drop
To vary stress drop, change the value for **stress_parameter** around line 89.  This value is in bars. 
### Rise Time
To vary rise time, multiply the 'dura' column of the generated .rupt files by some factor.  _i.e. If you want to double rise time, multiply that column by 2._  The script **risetime.py** does all of this should be run between steps 2 and 3.  After running this script continue on with the steps as normal. 
### Rupture Velocity    