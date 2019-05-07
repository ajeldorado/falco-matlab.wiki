# Welcome to the falco-matlab wiki! 

We will be adding new material piece by piece. The first documentation will focus on examples, with much of the finer detail left to the comments within the code for now. Then we will explain how to change the most important settings, such as the telescope aperture, coronagraph masks, and estimator and controller settings.

 
# What is FALCO?

The Fast Linearized Coronagraph Optimizer (FALCO) is an open-source toolbox of routines and example scripts for coronagraphic focal plane wavefront correction. The goal of FALCO is to provide a free, modular framework for the simulation or testbed operation of several common types of coronagraphs, and the design of coronagraphs that use wavefront control algorithms to shape deformable mirrors (DMs) and masks. FALCO includes routines for pair-wise probing estimation of the complex electric field and Electric Field Conjugation (EFC) control, and we ask the community to contribute other wavefront correction algorithms and optical layouts. FALCO utilizes and builds upon PROPER, an established optical propagation library. The key innovation in FALCO is the rapid computation of the linearized response matrix for each DM, which facilitates re-linearization after each control step for faster DM-integrated coronagraph design and wavefront correction experiments. FALCO is freely available as source code in MATLAB at github.com/ajeldorado/falco-matlab and is in development in Python 3.


# Matlab Versions and Libraries

FALCO was built and tested in Matlab 2017a and b. It may still work on older versions, but functionality is not guaranteed.

No Matlab toolboxes should be required for FALCO. However, the Parallel Computing Toolbox or Distributed Computing Toolbox can be used to parallelize some repetitive calculations by changing the value of a flag, "mp.flagParfor = true;". 

Please email the developer if you find that any other toolboxes are accidentally and/or unnecessarily used or called. There may be some instances of “imresize.m” still in the code. Calls to rms.m and sinc.m have been removed since those simple functions exist in the Signal Processing Toolbox. Thank you to Jason Kay for reporting the rms issue.

FALCO was written primarily on the MacOS operating system and used to a lesser extent on Windows and Linux systems. Please report any operating system-related FALCO bugs to the developer.


# Documentation and Support

FALCO is provided as-is and has no guarantee of performance. Nevertheless, reasonable attempts have been made to debug and troubleshoot the code, and the developers are still using and improving the software.

FORUM: There is now a forum at www.tapatalk.com/groups/falco/ for you to ask us questions about FALCO such as, "Why can't I find any documentation?" If there is anything especially confusing about FALCO, please ask for documentation on that topic and we will prioritize it.

DOCUMENTATION: We will experiment with the best way to document the code. For now we will try the Github Wiki at https://github.com/ajeldorado/falco-matlab/wiki 


# Installation Instructions

1) You need a MATLAB license and an install of MATLAB. Multi-wavelength simulations may need a desktop computer or server instead of a laptop to run. Monochromatic and/or lower-resolution trials usually run quickly on a laptop with a few GB of RAM.

2) Linking to PROPER (in MATLAB): Download the latest MATLAB version of the PROPER optical propagation library from SourceForge at [https://sourceforge.net/projects/proper-library/](https://sourceforge.net/projects/proper-library/). Wherever you decide to unzip and place the PROPER library on your machine, add the path to the PROPER folder to the MATLAB path. 
  A) You can temporarily do that by defining the variable "mp.path.proper" in each main script of config file you use, or 
  B) (better, but may not work on servers with restricted write permissions) Permanently adding PROPER to the MATLAB path with the commands 
       addpath(path/to/proper); savepath;
     where "path/to/proper" is the absolute file path on your computer for the PROPER directory. The command "savepath" will keep the directory you included in the "pathdef.m" file that MATLAB uses to look for the functions is expects. The pathdef.m file might not be writeable on a server without admin privileges. 

3) Try to run one the example script file _EXAMPLE_try_running_FALCO.m_ in the sub-folder *falco-matlab/main*. The only needed modifications are the FALCO and PROPER file path definitions listed near the very top of the script to be for your computer. FALCO must know where the FALCO library resides (given by "mp.path.falco") and where the PROPER library resides (given by "mp.path.proper" if it is not in MATLAB's path already). If the example script runs through with no errors, then all the file paths are set correctly.

4) Now go ahead and try some of the other example scripts in *falco-matlab/main*, which start with "EXAMPLE_", again adjusting the path definitions for the FALCO and PROPER libraries. For this initial functionality test, in the main script you should set the number of wavelengths to 1 (mp.Nsbp = 1;) and turn off the parallel computing  flag (mp.flagParfor = false;) for it to run quickly. I recommend finding the script closest to your intended purpose and starting to make changes from a copy of that.

