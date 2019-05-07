FALCO can perform focal plane wavefront control using [Electric Field Conjugation (EFC)](https://doi.org/10.1117/12.733122) or [Stroke Minimization](https://doi.org/10.1364/AO.48.006296). A comparison is [here](https://doi.org/10.1117/1.JATIS.2.1.011009). The controllers included in FALCO are:
a) EFC
    i) grid-search
    ii) planned (i.e.,scheduled)
b) [NOT IN STANDARD USE. Requires an install of *CVX Professional* and *Mosek* or *Gurobi*.] Constrained EFC or Stroke Minimization
    i) grid-search
    ii) planned (i.e.,scheduled)


# EFC
The simplest approach to zeroing out the E-field in the correction region of the image (aka the dark hole) would be to invert the linear response matrix going from the deformable mirror(s) (DMs) to the dark hole. In general, this response matrix, also called the control Jacobian, is rectangular and therefore not directly invertible; the left pseudoinverse is used instead. However, the left-pseudoinverse is generally ill-conditioned and needs regularization to prevent the solution from diverging. EFC uses Tikhonov regularization to stabilize the pseudoinverse. 

In FALCO, we give you two tuning knobs for EFC:
1) the coefficient of the regularization matrix at each iteration
2) the proportional gain applied to the whole DM command after computing it. (Usually in the range [0.5,1], with lower values used when the model of the optical system is poor.)
The two EFC options differ based on how these parameters are chosen.

## Grid-search EFC
### Explanation
The simplest--but not necessarily the best or fastest control strategy--is to let the controller take the step that improves the average normalized intensity in the dark hole the most. To do this, choose the grid-search controller, which computes and compares the average normalized intensity for every combination of regularization value and proportional gain. 

You have the option of getting the resulting dark hole from the actual images or from what the model expects the dark hole to be. This is set by the optional flag *mp.ctrl.flagUseModel*, whose default is false. Obtaining all the true images can take a very long time if you are using a testbed or a PROPER model, in which case you may want to set *mp.ctrl.flagUseModel = false;*. When using the simple, toy optical models to generate images, the results and time taken should be about the same either way.

### Usage example
*mp.controller = 'gridsearchEFC';* %--Note: name is case insensitive <br/>
*mp.dm_ind = [1 2 ];*              %--vector of DMs used in controller at ANY time (not necessarily all at once or all the time).<br/> 
*mp.ctrl.log10regVec = -6:1/2:-2;* %--log10 of the regularization exponents to try (often called Beta values) <br/>
*mp.ctrl.dmfacVec = [0.5,0.75,1];* %--Proportional gain terms to try applying to the total DM delta command. <br/>

## Planned EFC
### Explanation

### Usage example


