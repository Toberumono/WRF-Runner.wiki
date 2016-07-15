# Overview
The configuration file is a [JSON](https://en.wikipedia.org/wiki/JSON) file that is broken down into four primary sections:
- [General](#general) - Contains information used across the system
- [Module](#module) - Contains static information that describes how to access each Module
- [Path](#path) - Contains the source Path for each module
- [Timing](#timing) - Contains the global timing information and timing information for each Module

## Definitions
In order to avoid some confusion, the following terms will be used throughout this and other related pages.

* Simulation: The program as a whole
* Field: A named value within the configuration file
* Module: A sub-unit of the simulation that defines the logic needed to run a step of the simulation (i.e. WPS and WRF)

## Conventions
### Required
1. All keys in the configuration file are lowercase, and use '-' instead of ' '.
  * This includes the names of Modules
2. Strings that represent formulae start with an '='.
  * In order to have a non-formula String start with an '=', start the String with '\\=' in the configuration file - it will automatically be converted

### Recommended
1. All paths should be absolute paths wherever possible.
  * An absolute path is one that starts at the root of the filesystem

## Structural Properties

1. Other than [General](#general), every section has subsections with the same name as one of the modules. This is to facilitate both user-readable organization and data accessibility.
2. Each module can have its own named section in the root of the configuration file.
  * The [GRIB Module](https://github.com/Toberumono/WRF-Runner/wiki/Grib-Module) is the only one that uses this feature at this time.
3. There is a very flexible formula system built into the program as of version 4.0.0 - See the [Configuration Formula System](https://github.com/Toberumono/WRF-Runner/wiki/Configuration-Formula-System) page for details.  The important points to note if you aren't using formulae are:
  * String values that start with '=' will be considered to be formulae.
  * String values that start with "\\=" will be considered to be strings that start with the '=' character.
4. Every field has an expected type. In practice, this means that the field's value in the configuration file must be either an explicitly-defined value of that type or a formula that returns a value of that type.
  * The expected type of a field is listed in parentheses after its default value.
  * If a field can have values of multiple types, all of the field's valid types will be listed.
  * If a type is a List, the type of value within the list will be bracketed by '<' and '>' after List (i.e. a List of numbers would be List<Number> and a List of strings would be List<String>).
  * Some types are JSON objects with particular fields.  These will be listed by name and as a link to their description in the [Custom Types](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types) page.
5. The version in which a field was introduced is listed in parentheses after the field's expected type.
6. If a field is not found in the configuration file, the program will automatically use its default value.
  * The default value of each field is listed at the end of its description.
    * A default value of '[]' indicates that the default value is an empty List.
  * If the field does not have a default value, *required* will be listed at the end of its description instead.
7. All paths are expected to be either absolute paths or paths relative to the directory from which the simulation is being run. It is *highly* recommended to use absolute paths.

# Primary Sections

## Version
Although not technically a section, it is a root value of the configuration file.  It is used to track what changes need to be made to a configuration file in order to use it with the currently running simulation. (default: "1.0.0"; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html); version: 4.0.0)

## General
The General section is used for defining information used across the entire simulation.  These values are meant to be modified by end-users, although doing so is not generally necessary.

### Fields
These fields are not in a subsection of [General](#general).

* cleanup: Whether files that are no longer being used by the simulation should be deleted.  The deletion is implemented within each Module. (default: *true*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 2.1.5)
* working-directory: The path to the directory in which simulation data will be created and stored in. (*required*; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html); version: 2.1.5)
  * This directory must *only* include timestamped simulation output directories. Thus, it must either not exist or be empty when the automation script is first run.
* keep-logs: True indicates that the script should move log files out of the working directories. This is generally only useful in debugging. (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 1.6.1)
* always-suffix: True indicates that the script should add "+1" to simulation folder names. This is generally only useful if you expect to regularly have multiple simulations with the same start times. (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 1.7.0)
* max-kept-outputs: The maximum number of completed simulations to keep around (well, the data from them, anyway). A value of less than 1 disables automatic deletion. (default: *15*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 1.4.0)
* logging-level: The lowest level (as defined in [Java's Logging API](https://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html)) of messages to display while running. (default: "info"; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 4.0.0)
  * Valid String values are: "finest", "finer", "fine", "config", "info", "warning", "severe"
  * Valid integer values are: all valid integer values in Java
  * All values are internally converted to uppercase before being processed, so capitalization does not matter for these values.
* serial-module-execution: True indicates that only one Modules may be executed at a time. (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 5.1.0)
  * Setting this to *true* is recommended for systems with fewer than 4 processors.
* use-computed-times: If true, the times are computed at runtime using the values in the [Timing](#timing) section.  Otherwise, they are statically copied from the namelist files. (default: *true*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 5.3.2)


## Module
The Module section is used for defining information about Modules that is not intended to be changed by end-users. All of the fields in the Module section are actually fields within subsections named after the Module that they describe. The information in this section, other than the 'enabled' field, is not meant to be modified by end-users.

### Fields
* enabled: True indicates that the Module should be executed. (default: *true*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 4.0.0)
 * Modules are always loaded - this *only* controls whether the Module is executed
* class: The fully-qualified name of the Java class that defines the Module's logic (*required*; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html); version: 4.0.0)
* namelist: The relative path to the Module's namelist file from the Module's source directory. (default: none; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html); version: 4.0.0)
* dependencies: A list of Modules that must be completed before the Module can be run.  (default: []; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), List<String>; version: 4.0.0)

## Timing
The Timing section is used for defining how the start and end times of the Simulation and its Modules will be computed. Like the [Module](#module) section, all of the fields in this section are in subsections named after the Module that they describe. Unlike in the [Module](#module) section, there is also a subsection named, "global".  Instead of having default values, any unspecified fields inherit their values from those defined in "global". If **use-computed-times** in [General](#general) is *false*, this section is ignored.

### Structural Properties
1. Every subsection in Timing is an object that conforms to the specifications of the [Timing](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#timing) custom type.
2. There is a single required subsection, "global". Instead of defaults, the values of undefined fields in the other subsections are inherited from "global".
3. The "grib" subsection is a special case. See the information in the [GRIB Module's](https://github.com/Toberumono/WRF-Runner/wiki/Grib-Module) page for more information.

### Fields
Every subsection of the [Timing](#timing) section conforms to the specifications of the [Timing](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#timing) custom type.  In order to avoid cluttering this page, the descriptions of each field will be linked to their relevant type on the [Custom Types](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types) page.

* duration: The [Duration](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#duration) of the Simulation.
* offset: The [Offset](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#offset) from the rounded start time of the Simulation.
* rounding: The method by which the start time of the Simulation is [Rounded](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#round).
* clear: A convenience field for automatically setting all of the timing fields finer than the given one to 0. [Clear](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#clear)


# Module Sections

## GRIB
Configuration information for the GRIB data downloading Module.  More details on the Module's workings are available on the [GRIB Module's page](https://github.com/Toberumono/WRF-Runner/wiki/Grib-Module).

### Common

* url: The URL template to be used for downloading GRIB data.  See [Writing a GRIB URL](https://github.com/Toberumono/WRF-Runner/wiki/Grib-Module#writing-a-grib-url) for information on how to write it. (*required*; type: [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html); version: 4.0.0)
* max-concurrent-downloads: The maximum number of simultaneous active downloads that the GRIB module can have. (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 6.1.0)
* use-increment-duration: If *true*, the GRIB module's increment [Timing](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#timing) field's duration will be used to determine the last GRIB file's timestamp. This option should generally be left as *false*. (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 7.4.0)

### Timestep
These are used to increment the non-constant flags in the url template. Although none of the *timing-field* values are required, their sum (when converted to milliseconds) must be a positive value. See [Writing a GRIB URL](https://github.com/Toberumono/WRF-Runner/wiki/Grib-Module#writing-a-grib-url) for more information on how to determine what these values should be.

* wrap: If *true*, the Java [Calendar](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) system is used to appropriately wrap time values (e.g. 21 hours + 3 hours &rarr; 1 day, 0 hours).  If false, the time values are incremented without wrapping (e.g. 21 hours + 3 hours &rarr; 24 hours). (default: *false*; type: [Boolean](https://docs.oracle.com/javase/8/docs/api/java/lang/Boolean.html); version: 4.0.0)
* years: Number of years to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 7.1.0)
* months: Number of months to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 7.1.0)
* days: Number of days to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 4.0.0)
* hours: Number of hours to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 4.0.0)
* minutes: Number of minutes to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 4.0.0)
* seconds: Number of seconds to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 4.0.0)
* milliseconds: Number of milliseconds to step forward per file. (default: *0*; type: [Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html); version: 7.1.0)

## WRF
Configuration for the Module that runs the WRF processes (real.exe and wrf.exe).  It currently has a single field, **parallel**, which controls the parallelization of the Module.

### Common
* parallel: Controls whether and how the WRF module's wrf.exe process is parallelized. (default: *null*; type: [*parallel*](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#parallel); version: 5.2.0)

## WPS
Configuration for the Module that runs the WPS processes (ungrib.exe, geogrid.exe and metgrid.exe).  It currently has a single field, **parallel**, which controls the parallelization of the Module.

### Common
* parallel: Controls whether and how the WPS module's geogrid.exe and metgrid.exe processes are parallelized. (default: *null*; type: [*parallel*](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#parallel); version: 6.0.0)
