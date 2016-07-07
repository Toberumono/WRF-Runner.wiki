# Overview
The GRIB Module is used to download the GRIB data used by the WPS module for preprocessing.

# Timing
Due to the potential need for two different [Timing](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#timing) timing components, the GRIB Module's subsection of the timing section of the configuration file can be sub-divided into two subsections, both of which conform to the specifications in [Timing](https://github.com/Toberumono/WRF-Runner/wiki/Custom-Types#timing).  The first section, 'constant', inherits from 'global' like the other subsections of timing.  The second section, 'incremented', inherits from 'constant'.

If the GRIB Module's timing subsection is not divided into two parts, it is assumed that the 'constant' and 'incremented' subsections are identical.

# Writing a GRIB URL
## Instructions

1. Copy the URL for a *specific* data file of the type that you will be using in your simulation into an empty text file.
2. Copy the URL for *another specific* data file into the same text file as the first and compare it to the first one.
3. Within the URL there will be values that change day to day, but won't change during a run of your simulation.<br>
Replace these numbers with Java's [Date/Time formatter syntax](http://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html#dt).  A few common suffixes are listed here.
  - Y: current year (with at least 4 digits)
  - y: last two digits of the year
  - m: current month (with padding)
  - d: current day (with padding)
  - H: hour of the day (24-hour clock, with padding)
4. There will also be values that change during your simulation. (e.g. the timestamp for the specific hour of a file)<br>
Replace these with the same syntax that Java uses, but with the following modifications:
  - Instead of %t, use %i. e.g. %tH would become %iH
  - For minutes without padding, use i
  - For seconds without padding, use s
  - For milliseconds without padding, use q
5. Replace the URL in grib->url with the URL produced from the changes in steps 3 and 4.
6. Edit the grib->timestep subsection with the appropriate values so that the %iX values will update in sync with the values in your source.
7. Determine whether the values in the timestamp for specific files in a simulation wrap around (i.e. do the timestamps that change within the simulation read 0 days, 27 hours or 1 day, 3 hours?)
  * If the values wrap, set grib->timestep->wrap to *true*, otherwise, set grib->timestep->wrap to *false*.
8. Save the configuration - that's it.

## Example

1. The URLs:
  1. http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.20150805/nam.t00z.awip3d00.tm00.grib2
  2. http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.20150805/nam.t00z.awip3d03.tm00.grib2
  2. http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.20150806/nam.t00z.awip3d03.tm00.grib2
2. Differences:
  1. For this source, the date on the folder is constant for all of the data files used in a run.
  2. However, the timestamp towards the end, "awip3d00" changes to "awip3d03" for the second file.
  3. Because this is the hour, we know that we will need to set the hour field in the<br>
grib->timestep subsection to 3, and all of the other fields to 0
3. Change the parts of the URL that don't change within the run:
  1. "nam.20150805" becomes "nam.%tY%tm%td"
4. The URL after the first set of changes:
  1. http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.%tY%tm%td/nam.t00z.awip3d00.tm00.grib2
5. Change the parts of the URL that change within the run:
  1. "awip3d00" becomes "awip3d%iH"
6. The final URL:
  1. http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.%tY%tm%td/nam.t00z.awip3d%iH.tm00.grib2
7. Set the values in grib->timestep as described in step 2.
8. After checking the files for the simulation, we find that the hours field does not wrap, so we set grib->timestep->wrap to *false*.
  * Based on this URL: http://www.ftp.ncep.noaa.gov/data/nccf/com/nam/prod/nam.20150806/nam.t00z.awip3d03.tm27.grib2
8. That's it.
