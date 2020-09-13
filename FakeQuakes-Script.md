Here are the steps to filling out the **mentawai.fq.py** script:

### External Files Needed:
velocity model
fault model
.....
### Set the Globals
_These are found under the GLOBALS heading_

-**home** is the path to the main directory where your FakeQuakes project folder will be initialized. There needs to be a '/' at the end of the path name.

-**project_name** is the name of the project folder that will be initialized.

-**run_name** is the base name of the runs that will be generated. i.e. run_name='run' generates runs with the names run.000000, run.000001, etc...
### Set the Parameters
_These are found under the Run-time Parameters heading_

There are a lot of parameters, but not all of them need to be adjusted.  I am listing the ones that I had to change. 

-**ncpus** is the number of cpus used to run the code because it is parallelized. 

-**model_name** is the name of the velocity model already created.

-**fault_name** is the name of the fault model already created. 

-**distances_name** is the name of the distance matrix that will be created while running the code.  I named mine the name of my event 'Mentawai'. 

-**rupture_list** is the name of the file with the list of .rupt files generated.  It is usually called 'ruptures.list'.

-**UTM_zone** is the UTM time zone of the real event the synthetic are based off of. 

-**scaling_law** is the fault type of the event. Options are T, S, or N (thrust, strike-slip, normal). 

-**