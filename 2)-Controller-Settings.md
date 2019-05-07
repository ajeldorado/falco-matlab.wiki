FALCO can perform focal plane wavefront control using [Electric Field Conjugation (EFC)](https://doi.org/10.1117/12.733122) or [Stroke Minimization](https://doi.org/10.1364/AO.48.006296). A comparison is [here](https://doi.org/10.1117/1.JATIS.2.1.011009). The controllers included in FALCO are:<br/>
a) EFC<br/>
<nsbp/>    i) grid-search<br/>
<emsp/>    ii) planned (i.e.,scheduled)<br/>
b) [NOT IN STANDARD USE. Requires an install of *CVX Professional* and *Mosek* or *Gurobi*.] Constrained EFC or Stroke Minimization<br/>
<emsp/>    i) grid-search<br/>
<emsp/>    ii) planned (i.e.,scheduled)<br/>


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
Planned EFC lets you create your own schedule of what the regularization should be; currently, the proportional gain is not directly schedulable with planned EFC. If no best gain value has been previously chosen, then it defaults to 1. With planned EFC, you can choose:
* when to re-linearize the control Jacobian about the latest DM settings.
* when to specify the regularization directly
* when to perform a grid search over the regularization and proportional gain.
You define these with rows in a scheduling matrix called *mp.ctrl.sched_mat*, which is then used by the function *falco_ctrl_EFC_schedule_generator.m*. 
 
Here is the explanation for what the value in each column of *mp.ctrl.sched_mat* means:
* Column 1: Number of iterations in this stage 
* Column 2: log10(regularization) value. If there is any imaginary part, the whole imaginary component is a placeholder that is replaced by the current "best" regularization value found by the latest grid search. 
* Column 3: Which DMs to use (e.g., 12, 128, 129, or 1289) for control. Numbers have to be jammed together and can be in any order.  
* Column 4: flag (0 = false, 1 = true), whether to re-linearize the control Jacobian at that iteration.
* Column 5: flag (0 = false, 1 = true), whether to perform an EFC parameter grid search to find the set giving the best contrast. The imaginary part of the log10(regularization) in column 2 is replaced for that iteration with the optimal log10(regularization).



### Usage example (for learning syntax only)
*mp.controller = 'plannedEFC';* %--Note: name is case insensitive <br/>
*mp.dm_ind = [1 2 ];*              %--vector of DMs used in controller at ANY time (not necessarily all at once or all the time).<br/> 
*mp.ctrl.log10regVec = -6:1/2:-2;* %--log10(regularization) values to try (often called Beta values). Used only during grid-search steps. <br/>
*mp.ctrl.dmfacVec = [0.5,0.75,1];* %--Proportional gain terms to try applying to the total DM delta command. Used only during grid-search steps. <br/>
*mp.sched_mat = [...* <br/>
    *5, 1j, 12, 1, 1;...*    % = Perform 5 iterations of grid-search EFC using DMs 1 and 2. Relinearize the Jacobian each iteration. <br/> 
   *10, 1j-1, 12, 1, 1;...* % = Perform 5 iterations using DMs 1 and 2. The log10(regularization) is -1 smaller than the value chosen by the grid search. Relinearize the Jacobian each iteration.<br/> 
    *0, 0, 0, 1, 0;...*      % = Relinearize the Jacobian once, and don't do anything else.<br/>
   *10, 1j, 12, 0, 1;...*    % = Perform 10 iterations of grid-search EFC using DMs 1 and 2. No re-linearization performed.<br/>
   *5,  -2, 12, 0, 0;...*    % = Perform five iterations of EFC with log10(regularization) = -2 using DMs 1 and 2.<br/>
   *];*<br/>

*[mp.Nitr, mp.relinItrVec, mp.gridSearchItrVec, mp.ctrl.log10regSchedIn, mp.dm_ind_sched] = falco_ctrl_EFC_schedule_generator(mp.ctrl.sched_mat);* %--Get the necessary vectors created from your scheduling matrix. <br/>

