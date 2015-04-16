This file is the primary file used to reduce a single image. 

The file is defined from the FILE_PATH and FILE_NAME parameters in the config_file file or from inputs to the function (arguments 1 and 2 respectively).

If the DELETE_ALL parameter is set to True in the config_file then all directories created by previous reductions are erased. 

Then executes 'reduce_image.csh' on the file which is comprised of all reduction steps that are common for any file (calibrations, etc.)

Depending on which TASK is stipulated on config_file (RV or SPECTYPE), runs the run_csh_script.py with either the radial_velocity.csh or spectype.csh scripts as inputs. 

Cleans up after.