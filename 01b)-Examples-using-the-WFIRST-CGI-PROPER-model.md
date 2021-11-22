# DEPRECATED: Please use Phase C examples instead.

These examples are for Phase B. Please use the newer, Phase C example scripts for the Roman Space Telescope as described here: https://github.com/ajeldorado/falco-matlab/wiki/01-Example-Scripts#roman-coronagraph-instrument-examples.


# End-to-end WFSC Modeling of the WFIRST CGI with the Official PROPER Model and FALCO

All the pieces of the end-to-end WFIRST CGI diffractive optics model are available online but in separate places. The models provided allow you to simulate high-order wavefront sensing and control (WFSC) (that is, pair-wise probing and Electric Field Conjugation [EFC]) for each of the three coronagraph designs baselined for Phase B of the project. The key feature of these models is that they use a standalone PROPER prescription of the CGI as the full model in FALCO. This framework can be copied for other projects to use FALCO for WFSC and PROPER for a realistic full model.

**Steps**
1. Install FALCO from Github and PROPER from SourceForge. Refer to the [installation instructions](https://github.com/ajeldorado/falco-matlab/wiki/00%29-Installation-Instructions).

2. Clone or download the WFIRST CGI PROPER model repository from [https://github.com/ajeldorado/proper-models](https://github.com/ajeldorado/proper-models). It can be installed in any path; you just have to add that path to the Matlab path when running FALCO. The proper-models repo contains only code; to obtain the data files, see Step 3.

3. Download the zipped data files for the WFIRST CGI optics (coronagraph masks, wavefront error maps, and polarization aberration maps) from the [IPAC website](https://wfirst.ipac.caltech.edu/sims/Coronagraph_public_images.html#Error_Maps). Move the zipped folder to the desired location on your computer and then unzip it. The unzipped folder is named _phaseb_data_.

4. The WFIRST CGI example scripts are located in the FALCO repository in the folder _falco-matlab/wfirst_modeling/_.
The main scripts for the three **baselined** CGI coronagraph modes are:
* **HLC for narrow-FOV imaging**: `EXAMPLE_main_WFIRST_PhaseB_PROPER_HLC_baseline.m`
* **SPC for spectroscopy**: `EXAMPLE_main_WFIRST_PhaseB_PROPER_SPC_Spec_baseline.m`
* **SPC for wide-FOV imaging**: `EXAMPLE_main_WFIRST_PhaseB_PROPER_SPC_WFOV_baseline.m`

If you have **custom** coronagraph designs that you want to use instead, you can use the modified versions in which you have to specify the mask files in a similar format to the baselined designs:
* **HLC for narrow-FOV imaging**: `EXAMPLE_main_WFIRST_PhaseB_PROPER_HLC_custom.m`
* **SPC for spectroscopy**: `EXAMPLE_main_WFIRST_PhaseB_PROPER_SPC_Spec_custom.m`
In these cases, the custom mask files need to be put in sub-directories (that you must create) of the _phaseb_data_ folder, _phaseb_data/hlc_custom/_ for HLC or _phaseb_data/spc_custom/_ for SPC. 

Near the beginning of these scripts, make sure to add the MATLAB path the directories for the CGI proper models. For example:
* `%--Functions for when the full model uses PROPER`
* `addpath('~/Repos/proper-models/wfirst_cgi/models_phaseb/matlab');`
* `addpath('~/Repos/proper-models/wfirst_cgi/models_phaseb/matlab/examples');`

You will need to change the value of the variable `mp.full.input_field_rootname`, which is the absolute path and filename prefix of the pupil E-field files that need to be saved out from the PROPER model. You can choose any path for this.

You will also need to open the `EXAMPLE_defaults_*` file called at the beginning of the main script and edit the variable `mp.full.data_dir` to be the absolute path to your installation of _phaseb_data_. 

If you are testing a custom (non-baselined) design, you will need to define the paths and filenames for your custom masks. 

Ignore everything in each of the main scripts after the line saying, `% FLUX RATIO NOISE (FRN) ANALYSIS SECTIONS`. That code computes tables of performance values used for planet yield performance. The actual calculator that uses those tables is not released yet.
