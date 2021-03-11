Here are the steps to filling out and running the parameter file (**mentawai.fq.py**):

## External Files Needed:
**velocity model (.mod)**

 - This is a velocity profile model for the region where the synthetic scenarios are being generated. 
 - An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/avouac.mod

**fault model (.fault)**
 - This is a finely-discretized fault model that will be used to generate the rupture scenarios.  
 - An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/nepal.fault

**rupture model (.rupt)**
 - This is a mean slip model.  You only need this file if you want the synthetic slip models to resemble the overall slip pattern of the mean model.     
 - An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/nepal.rupt

**station info file (.gflist)**
 - This is a list of the stations and their coordinates. 
 - An example of this file is found here: https://github.com/dmelgarm/MudPy/blob/master/examples/forward_modeling/gps.gflist

## Parameters to Set:
There are a lot of parameters, but not all of them need to be adjusted.  I am listing the ones that I had to change.  They are listed in the order they appear in the script.  
### Globals
-**home** is the path to the main directory where your FakeQuakes project folder will be initialized. There needs to be a '/' at the end of the path name.

-**project_name** is the name of the project folder that will be initialized.

-**run_name** is the base name of the runs that will be generated. i.e. run_name='run' generates runs with the names run.000000, run.000001, etc...
### Run-time parameters
-**ncpus** is the number of cpus used to run the code because it is parallelized. 

-**model_name** is the name of the .mod file from the external files.

-**fault_name** is the name of the .fault file from the external files. 

-**distances_name** is the name of the distance matrix that will be created while running the code.  I named mine the name of my event 'Mentawai'. 

-**rupture_list** is the name of the file with the list of .rupt files generated.  It is usually called 'ruptures.list'.

-**UTM_zone** is the UTM time zone of the real event the synthetic are based off of. 

-**scaling_law** is the fault type of the event. Options are T, S, or N (thrust, strike-slip, normal). 
### Station Information
-**GF_list** is a file with the stations and their coordinates.  It is the .gflist from the external files.  If GNSS and SM stations are being used, there needs to be a separate .gfist for each.   

-**G_name** is the basename for the GFs that will be created. 

-**N_realizations** is the number of rupture scenarios you want to generate. 

-**Target_Mw** is the target magnitude you want the synthetics rupture scenarios to have. 
### Displacement and velocity waveform parameters
-**NFFT** and **dt** determine the length of the low-frequency waveforms.  NFFT is the number of pts in the record, dt is the sampling interval, and NFFT x dt is the length of the waveform records in seconds.
  - dt can be any sampling interval that gives a sampling rate of a couple Hz (samprate = 1/dt).  I recommend using a dt of 0.25 or 0.5. 
  - NFFT should be in powers of 2 
### High frequency waveform parameters
-**hf_dt** is the sampling rate of the high-frequency waveforms and **duration** is the length of the record in seconds.  We want this number to be close to the length of the low-frequency waveforms so that they can be combined easily.  
### Match filter parameters
-**fcorner** is the corner frequency for filtering.  This number needs to be between 0 and 1.
### Rupture parameters
-**time_epi** is the origin time you want for the rupture in UTCDateTime formate.

-**hypocenter** is the coordinates of the subfault where you want the hypocenter to be.  If you don't want to specify a hypocenter, set to __None__.

-**mean_slip_name** is the path to the mean slip model (.rupt file) if you are using one.  If you want to generate random slip patterns, set to __None__.  
## How to Run Script:
Near the top of the script, under "What do you want to do??" is a list of steps in the order they should be run.  If equal to 0, they won't run, and if equal to 1 they will run.

**I generated low-frequency displacement waveforms for GNSS stations and broadband acceleration waveforms for seismic stations.  Because of this, I initialized 2 sub-project folders in my home directory: one called 'disp' and one called 'acc'.  

**If you're only generating displacement waveforms, the .gflist file should contain the GNSS stations.  Run steps 2-5 in the disp folder.

**If you're generating acceleration waveforms, the .gflist file should contain the seismic stations.  Run steps 2-5 in the disp folder first and then run steps 3-7 in the acc folder.  The broadband waveforms are a combination of the low-frequency and high-frequency waveforms that are generated.  

1. **init=1** initializes the folder and subfolders that will be used for the rest of the steps.  
> After this step, the _.mod_, _.fault_, _.rupt_, and _.gflist_ files need to be placed in certain folders.  
The _.mod_ file should be placed in /home/project_name/structure/. 
The _.fault_ file should be placed in /home/project_name/data/model_info/. 
The _.rupt_ should be placed in /home/project_name/forward_models/. 
The _.gflist_ file should be placed in /home/project_name/data/station_info/.

2. **make_ruptures=1** generates the synthetic rupture scenarios. 
> Once this step has been run once, you can set **load_distances=1** for when you run this step again in the future.  To do this, all the files from /home/project_name/data/distances/ need to be copied and pasted into the new project's /data/distances/ folder.  This would be done between steps 1 and 2.  However, if any changes are made to the _.fault_ file, then **load_distances** should be set equal to 0 again.   

3. **make_GFs=1** creates the Green's functions.  
> Once this step has been run once, you can set **G_from_file=1** for when you run this step again in the future.  To do this, all the files from /home/project_name/GF/matrices/ need to be copied and pasted into the new project's /GF/matrices/ folder.  This would need to be done between steps 1 and 3.  However, if any changes are made to the _.fault_ or _.gflist_ files, then **G_from_file** should be set equal to 0 again. 

4. **make_synthetics=1** combines the instantaneous GFs with a slip-rate function so that we get how the displacement evolved over time. 

5. **make_waveforms=1** makes the low-frequency displacement waveforms.  
> If you are only generating displacement waveforms, i.e. for GNSS stations only, this would be the final step.  If you are also generating waveforms for seismic stations, continue on to step 6, but FIRST do these things:
> * copy everything from /disp/output/ruptures/ to /acc/output/ruptures/ 
> * copy everything from /disp/structure/ to /acc/structure/  
> * copy over the ruptures.list from /disp/data/ to /acc/data/

This is to make sure you are using the same rupture scenarios to generate data for both the GNSS and seismic stations. 

6. **make_hf_waveforms=1** makes the high-frequency waveforms. 

7. **match_filter=1** combines the low-frequency and high-frequency waveforms to create the final broadband waveforms.

## Varying Parameters:
The parameters varied for this tsunami earthquake research are _stress drop_, _rise time_, and _rupture velocity_.  
### Stress Drop
To vary stress drop, change the value for **stress_parameter** (~line 89).  This value is in bars. 
### Rise Time
To vary rise time, multiply the 'dura' column of the generated .rupt files (found in /home/output/ruptures/) by some factor.  _i.e. If you want to double rise time, multiply that column by 2._  The script **risetime.py** accomplishes all of this and should be run between steps 2 and 3.  After running this script continue on with the steps as normal. 
### Rupture Velocity    