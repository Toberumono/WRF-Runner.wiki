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
  + Note: MPICH2 appears to no-longer use this flag.  This option is now kept purely for backwards-compatibility and defaults to false.
* processors: The number of processors to allow WRF to use.  If you intend to continue using the computer on which you are running the simulation while the simulation is in progress, leave your system at least 2 processors.

###Common
These options are not in a subsection of general.  They affect all aspects of the script; however, they do not have any better location in the configuration file.  Therefore, they are collected here.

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
Settings for how the grib data is downloaded (This is only used if the wget feature is enabled)

###Common
These options are not in a subsection of grib.

* url: The URL template to be used for downloading grib data.  See [Writing a GRIB URL](https://github.com/Toberumono/WRF-Runner#writing-a-grib-url) for information on how to write it.
* wrap-timestep: If true, the Java Calendar system is used to appropriately wrap time values (e.g. 21 hours + 3 hours -> 1 day, 0 hours).  If false, the time values are incremented without wrapping (e.g. 21 hours + 3 hours -> 24 hours).

###Timestep
These are used to increment the non-constant flags in the url template.  Generally, hours should be the only non-zero value; however, the others are included just in case.  See [Writing a GRIB URL](https://github.com/Toberumono/WRF-Runner#writing-a-grib-url) for more information on how to determine what these values should be.

* days: Number of days to step forward per timestep.
* hours: Number of hours to step forward per timestep.
* minutes: Number of minutes to step forward per timestep.
* seconds: Number of seconds to step forward per timestep.

##Timing
Settings for calculating the appropriate start and end times of the simulation.

###Common
These options are not in a subsection of timing.

* use-computed-times: If true, then the times are computed at runtime using the values in this section.  Otherwise, they are statically copied from the namelist files.

###Rounding
These are used to set the first non-zero field in the time settings and give it a simple offset.

* enabled: Toggles this feature
* diff: A quick offset setting, can be previous, current, or next.  Generally, leaving this on current is advisable.
* fraction: A method of rounding the next finest (e.g. if rounding to days, hours) time field for the constant portion of the GRIB URLs to the largest multiple of the given fraction of the field's maximum value (e.g. for hours, a fraction value of 0.25 would result in 24 * 0.25 -> 6, which, at 1:00pm, would result in the hours field in the constant part of the GRIB URL being set to 12)
* magnitude: The first non-zero value.  While this can be second, minute, hour, day, month, or year, day is generally recommended.

###Offset
These are used to fine-tune the start time of the simulation.  These values *can* be negative.

* enabled: Toggles this feature
* days: Number of days to shift the start time by.  This field's magnitude should generally never exceed 2.
* hours: Number of hours to shift the start time by.  This field's magnitude should generally never exceed 48.
* minutes: While it is possible to set an offset with minutes, this is highly inadvisable and will cause the simulation to fail with the default dataset.
* seconds: While it is possible to set an offset with seconds, this is highly inadvisable and will cause the simulation to fail with the default dataset.

###Duration
These are used to control the duration of the simulation.  If this subsection is not in the configuration file, it will be populated using the values in the WRF namelist file.

* days: Number of days over which the simulation will be run
* hours: Number of hours over which the simulation will be run
* minutes: Number of minutes over which the simulation will be run
* seconds: Number of seconds over which the simulation will be run