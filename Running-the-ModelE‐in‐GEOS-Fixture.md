# Running ModelE Executable
When the ModelE-in-GEOS fixture was built the normal ModelE executable should have been built and placed in your .modelRc directory or however that was configured. So one can run that just like one would run modelE normally.
# Running ModelE in GEOS
Now I will detail how to run the ModelE-in-GEOS executable where the GEOS/MAPL framework is time stepping modelE and has hooked in "replay" if enabled. I will break this up into two parts the first running a "spinup" run with no replay. Then I will go over how to turn on replay. First thought is to copy all the files on Discover in this directory: `/discover/nobackup/bmauer/modele_in_geos_experiment_framework/` somewhere.
