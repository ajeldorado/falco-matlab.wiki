### _under development_

# Simple Examples

Please look at files in the folder `falco-matlab/main/` starting with `EXAMPLE_main_*` to see several working example scripts of what FALCO can do.


# End-to-end WFSC Modeling of the WFIRST CGI, Including a PROPER Model

All the pieces of the end-to-end WFIRST CGI diffractive optics model are available online but in separate places. The models provided allow you to simulate high-order wavefront sensing and control (WFSC) (that is, pair-wise probing and Electric Field Conjugation [EFC]) for each of the three coronagraph designs baselined for Phase B of the project. The key feature of these models is that they use a standalone PROPER prescription of the CGI as the full model in FALCO. This framework can be copied for other projects to use FALCO for WFSC and PROPER for a realistic full model.

**Steps**
1. Install FALCO from Github and PROPER from SourceForge. Refer to the [installation instructions](https://github.com/ajeldorado/falco-matlab/wiki/00%29-Installation-Instructions).

2. Clone or download the WFIRST CGI PROPER model repository from [https://github.com/ajeldorado/proper-models](https://github.com/ajeldorado/proper-models). It can be installed in any path; you just have to add that path to the Matlab path when running FALCO. Unzip the four zipped files in _proper-models/wfirst_cgi/data_phaseb/_.

3. Download the wavefront error maps for the WFIRST CGI optics from the [IPAC website](https://wfirst.ipac.caltech.edu/sims/Coronagraph_public_images.html#Error_Maps). The zipped folder is called _maps.zip_. Unzip the file _maps.zip_ and then move all the contents of that folder to the folder _proper-models/wfirst_cgi/data_phaseb/maps/_.


