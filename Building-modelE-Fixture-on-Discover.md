# Prerequisites
You will need the "mepo" package in your path. This can be obtained by adding the following line to your `.bashrc` or `.tcshrc`:
```
module use -a /discover/swdev/gmao_SIteam/modulefiles-SLES12
module load GEOSenv
```
Note this also can be done in the interactive shell rather than modifying your startup files.

# Building the Fixture
The first step is to clone this fixture i.e. go to repo [the fixture](https://github.com/GEOS-ESM/GEOS-ME) and simply clone it. From here building it is no different than building the GEOSgcm fixture by hand instructions of which can be found [here](https://github.com/GEOS-ESM/GEOSgcm#multiple-steps-for-building-the-model). I will repeat the steps here:
First navigate to the fixture you just cloned (by default it will be cloned into directory name GEOS-ME) and run mepo:
```
cd GEOS-ME
mepo clone
```
This will clone all the constituent repositories of the fixture, including modelE. This may take a few minutes. Once that is done you will need to load the modules needed to build. To load these, from the GEOS-ME directory if you are tcsh user run:
```
source @env/g5_modules
```
or if you are bash user
```
source @env/g5_modules.sh
```
**Before going on, jump to the next section about customizing modelE. Once you understood that and name any changes, set any environment variables needed, you can proceed.**

**Also make sure you .modelErc files does NOT have this: `BUILD_OUT_OF_SOURCE=YES`. If it does comment out or set to NO.**

Now in the GEOS-ME directory, create a build directory and navigate there:
```
mkdir build
cd build
```
Next you can issue the cmake command.
```
cmake ../ -DBASEDIR=$BASEDIR/Linux -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install
```
Finally you build also in the build directory
```
make -jN install
```
where N is the number of parallel processes. Unless you are on an interactive node you cannot use more than 2, so I would advise getting an interactive for this step, where you could use 8 to 12. At this point, you are done, if all went well you should see a directory named "install" in the GEOS-ME directory.

# Customizing modelE's Configuration
As part of this fixture when you run mepo it will clone ModelE. However since ModelE's configuration is baked in at compile time you must be cognizant of this. During the build process cmake builds ModelE as an external project and runs ModelE's normal build sequence which includes making a rundeck. To make a rundeck a template file is required and defaults to "geos_setup" which is one of the available templates in the modelE branch that will be cloned and based on the provided E2.2 rundeck I was given. If you need to modify the rundeck, you should modify this file before building. Note this geos_setup template includes the instructions to build the extra files needed for the MAPL/ModelE coupling. By default the name of the experiment/rundeck it creates is "geos_run".

Finally you will go to the `src/Components/@GEOSgcm_GridComp/CMakeLists.txt` file and change the MODELERC to your for your user name.
Alternatively all any one or all 3 of these (the rundeck template, the rundeck name to be created, the users modelers directory) can be modified by setting the following environment variables.
```
ModelE_Template
ModelE_Run
MODELERC
```