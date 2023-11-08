Q: I just finished a FALCO run. How can I find the mean Normalized Intensity vs Iteration?

A: It's stored in `out.InormHist`. Last updated: 06 Nov 2023 (PKP)




Q: How can I use the science camera to take an image of the dark hole with the testbed (real or simulated) in its current state?

A: Use the `falco_get_summed_image(mp)` function. Last updated: 06 Nov 2023 (PKP)



Q: How can I find the current mean Normalized Intensity (NI) inside the scoring region or correction region?

A. If you already have the image in units of NI (if not use the function above), execute the following commands `mean(summed_img(mp.Fend.corr.mask))` or `mean(summed_img(mp.Fend.score.mask))` where `summed_img `is your image in units of NI. Last updated: 07 Nov 2023 (PKP)