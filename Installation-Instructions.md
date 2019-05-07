# Installation Instructions

1) You need a MATLAB license and an install of MATLAB. Multi-wavelength simulations may need a desktop computer or server instead of a laptop to run. Monochromatic and/or lower-resolution trials usually run quickly on a laptop with a few GB of RAM.

2) Linking to PROPER (in MATLAB): Download the latest MATLAB version of the PROPER optical propagation library from SourceForge at [https://sourceforge.net/projects/proper-library/](https://sourceforge.net/projects/proper-library/). Wherever you decide to unzip and place the PROPER library on your machine, add the path to the PROPER folder to the MATLAB path. 
  A) You can temporarily do that by defining the variable *mp.path.proper* in each main script of config file you use, or 
  B) (better, but may not work on servers with restricted write permissions) Permanently adding PROPER to the MATLAB path with the commands 
       addpath(path/to/proper); savepath;
     where "path/to/proper" is the absolute file path on your computer for the PROPER directory. The command *savepath* will keep the directory you included in the "pathdef.m" file that MATLAB uses to look for the functions is expects. The *pathdef.m* file might not be writeable on a server without admin privileges. 

3) Try to run one the example script file _EXAMPLE_try_running_FALCO.m_ in the sub-folder *falco-matlab/main*. The only needed modifications are the FALCO and PROPER file path definitions listed near the very top of the script to be for your computer. FALCO must know where the FALCO library resides (given by "mp.path.falco") and where the PROPER library resides (given by *mp.path.proper* if it is not in MATLAB's path already). If the example script runs through with no errors, then all the file paths are set correctly.

4) Now go ahead and try some of the other example scripts in *falco-matlab/main*, which start with "EXAMPLE_", again adjusting the path definitions for the FALCO and PROPER libraries. For this initial functionality test, in the main script you should set the number of wavelengths to 1 (mp.Nsbp = 1;) and turn off the parallel computing  flag (mp.flagParfor = false;) for it to run quickly. I recommend finding the script closest to your intended purpose and starting to make changes from a copy of that.

5) (Optional--not used for regular functionality.) Download CVX from [cvxr.com](cvxr.com). Wherever you decide to unzip and place the PROPER library on your machine, add the path to the CVX directory to the MATLAB path (similar to how it was done for PROPER). Then, perform the CVX installation instructions listed on the CVX website.


# Matlab Versions and Libraries

FALCO was built and tested in Matlab 2017a and b. It may still work on older versions, but functionality is not guaranteed.

No Matlab toolboxes should be required for FALCO. However, the Parallel Computing Toolbox or Distributed Computing Toolbox can be used to parallelize some repetitive calculations by changing the value of a flag, *mp.flagParfor = true;*. 

Please email the developer if you find that any other toolboxes are accidentally and/or unnecessarily used or called. There may be some instances of *imresize.m* still in the code. Calls to *rms.m* and *sinc.m* have been removed since those simple functions exist in the Signal Processing Toolbox. Thank you to Jason Kay for reporting the rms issue.

FALCO was written primarily on the MacOS operating system and used to a lesser extent on Windows and Linux systems. Please report any operating system-related FALCO bugs to the developer.
