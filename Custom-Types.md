# Timing Types
The Timing type is used to describe how the Simulation will compute its start and end times from the time at which the program was launched.

## Definitions
1. Base time: The time at which the Simulation was launched with the fields finer than the field set to be kept by the [Clear](#clear) subsection set to 0.
2. Start time: The time at which the Simulation will be started.  This is computed by applying the [Round](#round) and [Offset](#offset) fields to the base time (in that order)
3. End time: The time at which the Simulation will be stopped.  This is computed by adding the [Duration](#duration) to the start time.

## Inheritance
In order to simplify the process of recording timing information, all of the Timing types have a tree-based inheritance structure that allows the values of almost every field to be implicitly defined.

The root of the inheritance hierarchy is the **global** subsection of the **timing** section in the configuration file.  Every other subsection of the **timing** section automatically fills in undefined fields with their values in **global**.  Additionally, every Timing-related custom type has an **inherit** field which can be set to *true*, which tells the Simulation to treat that field as if it were not defined. This is primarily for use in the lower-level custom types ([Clear](#clear), [Duration](#duration), [Offset](#offset), [Round](#round)), which, because they can, depending on their type, have very different fields, cannot inherit their values directly.

## Common Properties
1. The disabled type is a mode shared by all of the timing-related custom types.  This mode is essentially a passthrough, and is only used when the field is not defined in **global** and the Module-specific subsection.
2. The **type** field is used to set the subtype of the timing-related custom type. The different subtypes can have different fields and processing methods, although the majority of the timing-related custom types only have one subtype.
3. Every timing-related custom type (except for [Timing](#timing)) has an implicit list type.  This allows for any field within [Timing](#timing) to be declared as a list of fields of that type.
4. For values that refer to a particular [Calendar](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) field, valid values are:<br>*milliseconds*, *seconds*, *minutes*, *hours*, *days*, *months*, *years*
  * These are listed in decreasing fineness order.
  * These values will be listed as having the type, *calendar-field*.
  * Although *days*, *hours*, *minutes*, and *seconds* are supported by all of the default Modules and Custom Types, *years*, *months*, and *milliseconds* are not necessarily supported and may cause unexpected behavior.

## Timing
This is the collection type for the Timing-related custom types.

### Fields

* clear: Determines the finest time field to keep in the base time. (default: *disabled*; type: [Clear](#clear), List<[Clear](#clear)>; version: 4.0.0)
* duration: Determines the time range that the Simulation will cover. (default: *disabled*; type: [Duration](#duration), List<[Duration](#duration)>; version: 4.0.0)
* offset: Determines how far from the rounded time the Simulation's start time should be offset. (default: *disabled*; type: [Offset](#offset), List<[Offset](#offset)>; version: 4.0.0)
* round: Determines how the Simulation's base time will be rounded after [Clear](#clear) has been applied. (default: *disabled*; type: [Round](#round), List<[Round](#round)>; version: 4.0.0)

## Clear
These are used as a convenience method to quickly round time fields finer than the given field to zero prior to the base value being stored. This is useful primarily for simplifying timestamps and other preparatory processes.

### Implementations

#### Standard
This implements simple round-to-zero logic.  All [Calendar](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) values finer than the one given in the **keep** field are set to their minimum logical value according to the [Calendar](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) implementation.

##### Fields
* keep: Determines the finest time field to *not* round to its minimum value. (*required*; type: *calendar-field*; version: 4.0.0)
  * The minimum value is typically 0.

## Duration
These are similar to [Offset](#offset), except that they are used to specify for how long the Simulation is to be run.

### Implementations
The default implementation is *standard*.

#### Standard
This implements simple wrapped addition logic. All values are integers; however, they do not need to fit within the [Calendar's](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) ranges for them (hours = 32 and days = 1, hours = 8 are equivalent).

##### Fields
* years: The number of years for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* months: The number of months for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* days: The number of days for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* hours: The number of hours for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* minutes: The number of minutes for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* seconds: The number of seconds for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* milliseconds: The number of milliseconds for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)

## Offset
These are similar to [Duration](#duration), except that they are used to specify how far the actual start time of the Simulation should be offset from the [rounded](#round) base time.

### Implementations

#### Standard
This implements simple addition logic. All values are integers; however, they do not need to fit within the [Calendar's](https://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html) ranges for them (hours = 32 and days = 1, hours = 8 are equivalent).

##### Fields
* years: The number of years for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 7.1.0)
* months: The number of months for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 7.1.0)
* days: The number of days for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* hours: The number of hours for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* minutes: The number of minutes for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* seconds: The number of seconds for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 4.0.0)
* milliseconds: The number of milliseconds for which the Simulation is to be run. (default: *0*; type: *Integer*; version: 7.1.0)

## Round
Documentation of this feature is in progress.
