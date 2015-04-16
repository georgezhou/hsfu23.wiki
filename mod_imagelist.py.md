This script loops through all files in the stipulated directory and looks at the OBJECT keyword (in the master branch) or at the IMAGETYP keyword (in the generalised branch). It populates a python list with any files that are *not* identified as calibration frames and outputs a file containing this list for use in the [main_all.csh](https://github.com/georgezhou/hsfu23/wiki/main_all.csh) script.

