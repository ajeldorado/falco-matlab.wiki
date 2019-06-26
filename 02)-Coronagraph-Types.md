Several coronagraph types are included with examples in FALCO. The type of coronagraph is defined as a string with the variable `mp.coro`, which is case insensitive.

# Supported types of coronagraphs:
* **Hybrid Lyot Coronagraph (HLC)**: This coronagraph uses deformable mirrors, a phase- and amplitude- altering focal plane mask, and a Lyot stop. Choose by setting `mp.coro = 'HLC'`. The HLC option is the only one using actual material properties to represent the FPM.
* **Lyot Coronagraph (LC)**: This coronagraph uses an opaque occulting spot focal plane mask and a Lyot stop. Choose by setting `mp.coro = 'LC'`. Use this mode to make a Deformable-Mirror Lyot Coronagraph (DMLC), which is just an LC with the DMs used to make the dark hole higher contrast.
* **Apodized Pupil Lyot Coronagraph (APLC)**: This coronagraph uses a pupil apodizer mask, an opaque occulting spot focal plane mask and a Lyot stop. Choose by setting `mp.coro = 'LC'` and `mp.flagApod = true`.
* **Spatially-Filtered Lyot Coronagraph (FLC)**: This is the same as a Lyot coronagraph except that the FPM is also opaque beyond a specified radius. Choose by setting `mp.coro = 'FLC'`.
* **Shaped Pupil Lyot Coronagraph (SPLC)**: This is the same as an Apodized Pupil Lyot coronagraph except that the FPM is also opaque beyond a specified radius. Choose by setting `mp.coro = 'SPLC'` or `mp.coro = 'FLC'`, and for either case set `mp.flagApod = true`.
* **Vortex Coronagraph (VC)**: This coronagraph uses vortex FPM and a Lyot stop. Choose by setting `mp.coro = 'VC'` or `mp.coro = 'vortex'`. 
* **Roddier Coronagraph**: This coronagraph uses a pi-phase-shifting circular FPM and a Lyot stop. Choose by setting `mp.coro = 'Roddier'`. The spot is programmed to exhibit lambda0/lambda chromaticity. The Roddier option has not been well tested, so use at your own risk. 

If it wasn't clear from the descriptions above, any of the cases above can include a pupil apodizer by setting the apodizer flag to true, `mp.flagApod = true`. Otherwise, set the flag to false.

Other types of coronagraphs are not currently included. PIAA is not included because we do not have experience with the sampling requirements needed for accurate propagation .


# Coronagraph-Specific Variables
_under development_