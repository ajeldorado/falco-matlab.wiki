Q: I just finished a FALCO run. How can I find the mean Normalized Intensity vs Iteration?

A: It's stored in `out.InormHist`. Last updated: 06 Nov 2023 (PKP) <br><br>

Q: How can I use the science camera to take an image of the dark hole with the testbed (real or simulated) in its current state?

A: Use the `falco_get_summed_image(mp)` function. Last updated: 06 Nov 2023 (PKP) <br><br>

Q: How can I find the current mean Normalized Intensity (NI) inside the scoring region or correction region?

A: If you already have the image in units of NI (if not use the function above), execute the following commands `mean(summed_img(mp.Fend.corr.mask))` or `mean(summed_img(mp.Fend.score.mask))` where `summed_img `is your image in units of NI. Last updated: 07 Nov 2023 (PKP) <br><br>


Q: How can I simulate a testbed using FALCO? <br>


A: Set mp.flagSim to true. Last updated: 19 Mar 2024 (PKP) <br><br>

Q: How can I add noise to my images, when doing simulations?

A: In falco_set_optional_variables.m set mp.flagImageNoise = true. The falco_get_summed_image.m  will eventually call the  falco_add_noise_to_subband_image.m function. The call stack looks like: falco_get_summed_image.m -> falco_get_sbp_image.m -> falco_get_sim_sbp_image.m -> falco_add_noise_to_subband_image.m. Last updated: 19 Mar 2024 (PKP) <br><br>

Q: What variable stores the scoring region mask and correction region mask? <br>
A: mp.Fend.score.mask and mp.Fend.corr.mask. Last updated: 25 Mar 2024 (PKP) <br><br>
