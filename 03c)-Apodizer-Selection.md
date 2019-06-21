_Documentation in progress_

To use an apodizer in a FALCO trial, first set the flag `mp.flagApod=true;` in the config file. 

To put the apodizer before the DMs, treat the apodizer as the telescope pupil and load it at plane P1 in variables `mp.P1.full.mask` and `mp.P1.compact.mask` in the main script or config file. FALCO does not currently support generating an apodizer at plane P1. In this case, leave the apodizer generation flags set to false, `mp.full.flagGenApod=false;` and `mp.compact.flagGenApod=false;`.

During initialization of a FALCO trial, you can choose to load or generate an apodizer after the DMs at plane P3. To provide your own apodizer, load it at plane P3 in variables `mp.P3.full.mask` and `mp.P3.compact.mask` in the main script or config file. Leave the apodizer generation flags set to false, `mp.full.flagGenApod=false;` and `mp.compact.flagGenApod=false;`.

FALCO can currently generate three types of apodizers to go at plane P3: simple, ring, or grayscale. These are computed in the function `falco-matlab/setup/falco_config_gen_chosen_apodizer.m`
* Simple
* ring 
* grayscale
* 

