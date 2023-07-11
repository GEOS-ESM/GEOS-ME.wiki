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