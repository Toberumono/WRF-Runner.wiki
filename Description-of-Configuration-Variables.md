This page is contains a fairly exhaustive description of the variables available in the configuration.json file.

##General
###Features
These toggles enable or disable steps within the script.  The default script contains three steps:

1. wget
2. wps
3. wrf

For most setups, all three must be enabled for a successful run.<br>
If you are using a script with additional steps, then you can add a value with the key equal to the name given to the step in the code.  If a step's name is not in the list, it is assumed to be enabled.

###Parallel
These options control how the WRF step is called with respect to parallelization support.

* is-dmpar: This tells the script whether WRF was set up with DMPAR mode.  This is effectively the toggle for all parallel components.
* boot-lam: True indicates that the mpich call should include the boot flag.  This should only be used on personal machines that will not have another mpich process running on them.
  + Note: Mpich appears to no-longer use this flag.  This option is now kept purely for backwards-compatibility and defaults to false.
* processors: The number of processors to allow WRF to use.  If you intend to continue using the computer on which you are running the simulation while the simulation is in progress, leave your system at least 2 processors.

###Common
These options affect all aspects of the script or simply do not have a better spot.

* cleanup: True indicates that the script will call the CleanupFunction provided with each step.  This, for instance, automatically deletes the files downloaded in the wget step and the temporary files created in the wps step when they are no longer needed.
* keep-logs: True indicates that the script should move log files out of the working directories.  This is generally only useful in debugging.
* always-suffix: True indicates that the script should add "+1" to simulation folder names.  This is generally only useful if you expect to have multiple simulations with the same start times.
* max-kept-outputs: The maximum number of completed simulations to keep around (well, the data from them, anyway).  A value of less than 1 disables automatic deletion.
* working-directory: The path to the directory in which simulation data will be created and stored in.  This directory must *only* include timestamped simulation output directories.  In other words, it must either not exist or be empty when the automation script is first run.

##Paths
These are absolute paths to the executable directories by the steps loaded in the program.  Every step that needs to have some executables linked into the working directory *must* have a value here.
The default values are:

* wrf: The path to the WRF *root* directory.
* wps: The path to the WPS *root* directory.

##Grib
###Common