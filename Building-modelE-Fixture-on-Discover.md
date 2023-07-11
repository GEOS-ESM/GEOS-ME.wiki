# Prerequisites
You will need the "mepo" package in your path. This can be obtained by adding the following line to your `.bashrc` or `.tcshrc`:
```
module use -a /discover/swdev/gmao_SIteam/modulefiles-SLES12
module load GEOSenv
```
Note this also can be done in the interactive shell rather than modifying your startup files.

# Building the Fixture
The first step is to clone this fixture i.e. go to repo [the fixture](https://github.com/GEOS-ESM/GEOS-ME) and simply clone it. From here building it is no different than building the GEOSgcm fixture by hand instructions of which can be found [here](https://github.com/GEOS-ESM/GEOSgcm#multiple-steps-for-building-the-model). I will repeat the steps here:
First navigate to the source of the fixture you just cloned and run mepo:
```
cd GEOS-ME
memo clone
```
This will clone all the constituent repositories of the fixture, including modelE. This may take a few minutes. Once that is done you will need to load the modules needed to build. To load these, from the GEOS-ME directory on tcshr:
```
source @env/g5_modules
```
or in bash
```
source @env/g5_modules.sh
```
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
where N is the number of parallel processes. Unless you are on an interactive node you cannot use more than 2, so I would advise getting an interactive or this step, where you could use 8 to 12. At this point, you are done, if all went well you should see a directory named "install" in the GEOS-ME directory.

# Customizing modelE's Configuration