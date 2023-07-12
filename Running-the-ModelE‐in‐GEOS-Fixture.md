# Running ModelE Executable
When the ModelE-in-GEOS fixture was built the normal ModelE executable should have been built and placed in your .modelRc directory or however that was configured. So one can run that just like one would run modelE normally.
# Running ModelE in GEOS
Now I will detail how to run the ModelE-in-GEOS executable where the GEOS/MAPL framework is time stepping modelE and has hooked in "replay" if enabled. I will break this up into two parts the first running a "spinup" run with no replay. Then I will go over how to turn on replay. First thought is to copy all the files on Discover in this directory: `/discover/nobackup/bmauer/modele_in_geos_experiment_framework/` somewhere.
# Running the Spinup with no Replay
First I will detail how to run the spinup. We will have to modify both modelE input file "I" and the various input files for GEOS as well. 
## Copying boundary condition linking files 
The first step is to copy over the scripts that modelE produces for the rundeck to link in the boundary conditions it needs so modelE can well run. In the example directory I have included the "stock" ones from the default rundeck that are `geos_runln` and `geos_runuln`. If you changed the name of the rundeck you will need to copy those files here. But please keep the names, i.e. if you named your rundeck cute_kittens, then copy `cute_kittens_runln` from your `.modelRc` directory (or whatever else you setup this up as) to `geos_runln` in the directory.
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
in the example above is 1 day, 21 hours but this can be however long you want, **just make sure you end at 3, 9, 15, or 21z** as you must start at one of those times for the replay that will come next.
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

## Execute gcm_run.j
In theory all you need to do now is execute gcm_run.j either via a batch job or an interactive node. Right now the model is set to run on 12 processors. You can change this by modifying the `NY:` parameter in the `AGCM.rc` to match the number of mpi processes you want to use.

# Running Replay After the Spinup
If all that went successfully you should have a scratch directory where the previous segment ran. You need the fort.2.nc file from scratch to the experiment directory which was modelE's checkpoint from the coldstart run as you will need to for the next part.
Now modify the gcm_run.j, at the end your will see this:
```
# Block for coldstart
 cp ../I.coldstart I
 cp ../cap_restart.coldstart cap_restart
 cp ../CAP.rc.coldstart CAP.rc
 cp ../AGCM.rc.coldstart AGCM.rc
set       NX  = `grep '^\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`
set       NY  = `grep '^\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`
@ MODEL_NPES = $NX * $NY
 $RUN_CMD $MODEL_NPES $GEOSBIN/GEOSgcm.x --logging_config 'logging.yaml'

# Block for replay
 #cp ../fort.2.nc fort.2.nc
 #cp ../I.after_spin I
 #cp ../cap_restart.after_spinup cap_restart
 #cp ../CAP.rc.after_spinup CAP.rc
 #cp ../AGCM.rc.after_spinup AGCM.rc
#set       NX  = `grep '^\s*NX:'             $HOMDIR/AGCM.rc | cut -d: -f2`
#set       NY  = `grep '^\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`
#set       NY  = `grep '^\s*NY:'             $HOMDIR/AGCM.rc | cut -d: -f2`
 #$RUN_CMD $MODEL_NPES $GEOSBIN/GEOSgcm.x --logging_config 'logging.yaml'
```
comment out all the lines under `Block for coldstart` and uncomment all the lines under `Block for replay`.

Now we are going to do the same thing and modify the `.after_spinup` files at will be copied the plain .rc files in scratch. Set the cap_restart.after_spinup to where you left off the spinup run, set the CAP.rc.after_spinup to the desire length. **Note this must be a multiple of 6 hours for replay.** Modify the `INPUTZ` section of `I.after_spinup` file to match the start time and segment length you set in the GEOS files. This `I.after_spinup` is set to the mode where it uses `fort.2.nc` to restart modelE. The `AGCM.rc.after_spinup` has these lines that tell it to do a replay to MERRA2:
```
REPLAY_ANA_EXPID:   MERRA-2
REPLAY_ANA_LOCATION: /discover/nobackup/projects/gmao/merra2/data
REPLAY_MODE: Regular
REPLAY_FILE: /discover/nobackup/projects/gmao/merra2/data/ana/MERRA2_all/Y%y4/M%m2/MERRA2.ana.eta.%y4%m2%d2_%h2z.nc4
```
If you comment out those 4 lines, it turns off replay. Finally as a sanity check, you can leave replay on, but tell it not to actually apply the increment, so it will do the extra forward time loop for the predictor but you change all the following to "NO" it will not apply the increments and it should match a non-replay run, all other things being equal. If it does not, either there the two runs were in fact not equal or there's a bug and the model state is not being restored properly after the extra predictor run
```
   REPLAY_P:  YES    #  (Default: YES)
   REPLAY_U:  YES    #  (Default: YES)
   REPLAY_V:  YES    #  (Default: YES)
   REPLAY_T:  YES    #  (Default: YES)
   REPLAY_QV: YES    #  (Default: YES)
   REPLAY_O3: YES    #  (Default: YES)
   REPLAY_TS: YES    #  (Default:  NO)
```
Finally just submit or run `gcm_run.j`, note that this will erase any existing scratch directory, so be sure you grab what you want from the previous run if any.

# Final Notes
Note that you could do the spinup and replay all in one execution of the gcm_run.j if you uncommented both blocks and modify a few lines of the script (just don't bother copying the fort.2.nc to scratch from the experiment directory) but I broke it up for clarity in the instructions.