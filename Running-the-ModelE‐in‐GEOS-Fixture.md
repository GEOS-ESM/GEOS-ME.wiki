# Running ModelE Executable
When the ModelE-in-GEOS fixture was built the normal ModelE executable should have been built and placed in your .modelRc directory or however that was configured. So one can run that just like one would run modelE normally.
# Running ModelE in GEOS
Now I will detail how to run the ModelE-in-GEOS executable where the GEOS/MAPL framework is time stepping modelE and has hooked in "replay" if enabled. I will break this up into two parts the first running a "spinup" run with no replay. Then I will go over how to turn on replay. First thought is to copy all the files on Discover in this directory: `/discover/nobackup/bmauer/modele_in_geos_experiment_framework/` somewhere.
# Running the Spinup with no Replay
First I will detail how to run the spinup. We will have to modify both modelE input file "I" and the various input files for GEOS as well. 
## Copying boundary condition linking files 
The first step is copy over the scripts that modelE made to link in the boundary conditions it needs. In the example directory I have included the "stock" ones from the default rundeck that are `geos_runln` and `geos_runuln`. If you changed the name of the rundeck you will need to copy those files here. But please keep the names, i.e. if you named your experiment cute_kittens, then copy `cute_kittens_runln` from your `.modelRc` directory to `geos_runln` in the directory.
## Modifying the gcm_run.j script
Next we need to modify the gcm_run.j script to point to your build. Currently you will see these 4 lines, you need to change them to point to your installation directory (i.e. the `install` directory that was created during the build), wherever you put that.
```
setenv GEOSDIR          /gpfsm/dswdev/bmauer/models/modele_clara_mods/GEOS-ME/install-release
setenv GEOSBIN          /gpfsm/dswdev/bmauer/models/modele_clara_mods/GEOS-ME/install-release/bin
setenv GEOSETC          /gpfsm/dswdev/bmauer/models/modele_clara_mods/GEOS-ME/install-release/etc
setenv GEOSUTIL         /gpfsm/dswdev/bmauer/models/modele_clara_mods/GEOS-ME/install-release
```
## Modifying input files
GEOS uses 3 files that you need to modify. These are the `cap_restart` which tell it what time to start, the `CAP.rc` that controls how long the model runs, and `AGCM.rc` which controls other parameters such as the model layout and replay. We will have to make sure these are matching the parameter related to time defined in modelE's `I` file.

For the "coldstart" we will modify the files that the run script will copy in particular notice there are several files that have ".coldstart" at the end. We will modify these and gcm_run.j will copy them to files without the "coldstart" at the end. From my understanding of modelE given the rundeck for coldstart without a `fort.1.nc` or `fort.2.nc` file we need to start at 0z on the first of the year. For first thing change the `cap_restart.coldstart` to the year you want to start at, it should be obvious from looking at the file how to do that. Next modify this line in the `CAP.rc.coldstart`
```
JOB_SGMT:     00000001 210000
```
in the example above is 1 day, 21 hours but this can be however long you want, just make sure you end at 3, 9, 15, or 21z as you must start at one of those times for the replay that will come next.
Finally modify the `I.coldstart` to be consistent with those 2 files so modify these lines
```
 &INPUTZ
 YEARI=2000,MONTHI=1,DATEI=1,HOURI=0,IYEAR1=2000,
 YEARE=2000,MONTHE=1,DATEE=1,HOURE=21,
 /

 &INPUTZ_cold
 ISTART=8,IRANDI=0, YEARE=2000,MONTHE=1,DATEE=1,HOURE=21,
 /
```
to be consistent with whatever start time and length you set in the GEOS files.

## Running the modelE
In theory all you need to do now is execute gcm_run.j either via a batch job or an interactive node. Right now the model is set to run on 6 processors. You can change this by modifying the `NY:` parameter in the `AGCM.rc` to match the number of mpi processes you want to use.