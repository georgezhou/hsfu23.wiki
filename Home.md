# Pipeline description

This page is dedicated to a description of what this pipeline does. The version of this pipeline on the master branch is designed for HAT South candidate follow-up with the WiFeS spectrograph on the 2.3m ANU telescope at Siding Spring and has been used for data taken for this purpose taken according to the observer instructions given by the HATSouth team (see members for more information).

The generalised branch is in place as an attempt to make this pipeline general to any data taken with WiFes. This effort will be used to compare the performance of this pipeline versus the pyWifes modules and custom software written by others. Potentially pyWifes modules may be included for generalisation purposes.

Links to pages describing the inner workings of each file will be presented throughout. The following image (to be included) shows a flowchart of what steps are taken in the pipeline. 

SPACE FOR FLOWCHART


The pipeline is executed on either single files or all non-calibration fits files in a given directory using the '[main.csh](https://github.com/georgezhou/hsfu23/wiki/main.csh)' or '[main_all.csh](https://github.com/georgezhou/hsfu23/wiki/main_all.csh)' files.  The main_all.csh script is used to go through the header keywords on each fits file in the directory indicated and run 'main.csh' on all of them. Therefore, critically, the 'main.csh' is the real trigger for the pipeline. 

Inputs for these and other scripts are contained in the config_file and param_file. The config_file is very self-explanatory, and should be the file changed before every reduction that sets up the reduction options. The param_file is a settings file for the inner workings of the pipeline, with definitions that should be explained in later steps of this documentation. 

---------------------------

Once the '[main.csh](https://github.com/georgezhou/hsfu23/wiki/main.csh)' file is executed, the first step is to reduce the image being given as an input. The script [reduce_image.csh](https://github.com/georgezhou/hsfu23/wiki/reduce_image.csh) is used for this purpose. 