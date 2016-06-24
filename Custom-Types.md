# Timing Types
The Timing type is used to describe how the Simulation will compute its start and end times from the time at which the program was launched.

## Definitions
1. Base time: The time at which the Simulation was launched with the fields finer than the field set to be kept by the [Clear](#clear) subsection set to 0.
2. Start time: The time at which the Simulation will be started.  This is computed by applying the [Round](#round) and [Offset](#offset) fields to the base time (in that order)
3. End time: The time at which the Simulation will be stopped.  This is computed by adding the [Duration](#duration) to the start time.

## Inheritance
In order to simplify the process of recording timing information, all of the Timing types have a tree-based inheritance structure that allows the values of almost every field to be implicitly defined.

The root of the inheritance hierarchy is the 'global' subsection of the 'timing' section in the configuration file.  Every other subsection of the 'timing' section automatically fills in undefined fields with their values in 'global'.  Additionally, every Timing-related custom type has an 'inherit' field which can be set to *true*, which tells the Simulation to treat that field as if it were not defined. This is primarily for use in the lower-level custom types ([Clear](#clear), [Duration](#duration), [Offset](#offset), [Round](#round)), which, because they can, depending on their type, have very different fields, cannot inherit their values directly.

## Common Properties
1. The disabled type is a mode shared by all of the timing-related custom types.  This mode is essentially a passthrough, and is only used when the field is not defined in 'global' and the Module-specific subsection.
2. The 'type' field is used to set the subtype of the timing-related custom type. The different subtypes can have different fields and processing methods, although the majority of the timing-related custom types only have one subtype.
3. Every timing-related custom type (except for [Timing](#timing)) has a list type.  This allows for any field within [Timing](#timing) to be declared as a list of fields of that type.

## Timing
This is the collection type for the Timing-related custom types.

### Fields

* clear: Determines the finest time field to keep in the base time. (default: *disabled*; type: [Clear](#clear), List<[Clear](#clear)>; version: 4.0.0)
* duration: Determines the time range that the Simulation will cover. (default: *disabled*; type: [Duration](#duration), List<[Duration](#duration)>; version: 4.0.0)
* offset: Determines how far from the rounded time the Simulation's start time should be offset. (default: *disabled*; type: [Offset](#offset), List<[Offset](#offset)>; version: 4.0.0)
* round: Determines how the Simulation's base time will be rounded after [Clear](#clear) has been applied. (default: *disabled*; type: [Round](#round), List<[Round](#round)>; version: 4.0.0)

## Clear
Documentation of this feature is in progress.

## Duration
Documentation of this feature is in progress.

## Offset
Documentation of this feature is in progress.

## Round
Documentation of this feature is in progress.
