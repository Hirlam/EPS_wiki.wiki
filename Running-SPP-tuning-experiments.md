### Introduction

A special setup/experiment has been created to speed up the SPP parameter tests. Only SPP perturbations are on, everything else is the same between the members (also the boundaries). This is to test and tune the individual SPP parameters. The control (for the two chosen periods and the MetCoOpB domain) have been run beforehand, and this special setup uses this control and only run the members, with no need for running assimilation and only running the 12 UTC cycle, which speeds up considerably. Note that in config_exp.h you should have USE_ARCUS=yes, even though ARCUS is not actually used (so you don't need to have access to ARCUS to be able to use this setup). The boundary data is stored on hpcperm and the experiment is set up to read these for the two periods. 

The two periods are as mentioned in "Test periods": 7-21 July 2022 and 14-28 February 2023. 

Step-by-step to set up the experiment in your hm_home catalog:

1. copy experiment ~hlam/hm_home/child_exp_dev_CY46h1_eps to your hm_home catalog and give it an appropriate name: cp -R ~hlam/hm_home/child_exp_dev_CY46h1_eps/* my_exp/.
2. In ecf/config_exp.h set appropiate PAREXPUSER (this is the user ID of the one that ran the corresponding control run). It is fai for 7-21 July 2022 and snh for 14-28 February 2023. Start your experiment from 12UTC.
3. Do your experiment specific SPP changes in nam/harmonie_namelists.pm
4. Start your experiment with "start" (we do a cold start for this type of experiments)

See "Parameters to test" for the parameters we would like to have tuned, and add your name next to the one you chose to work with. We have some cy43 results to build on: https://hirlam.org/trac/wiki/HarmonieSystemDocumentation/EPS/Explist_SPP_cy43

For verification you might want to include the control member. The vfld files for the control for the two periods are here: /ec/res4/scratch/fai/vfld/control_dev_CY46h1_eps

### Test periods

Test periods (suggested by Karl-Ivar):
Summer: 7-21 July 2022. Reason: 10-17 July there were problems with showers over the southern parts of the MetCoOp domain. Around 21st an extreme heatwave in the southern part of the MetCoOp domain.  

Winter: 14 - 28 February 2023. A period with changing weather, both cold and mild.


### Parameters to test

| Perturbation    | Perturbs    | Responsible |
| :-----------    | :----------- | :----------- |
|P1: `LPERT_PSIGQSAT`            | `VSIGQSAT`             | Done? |
|P3: `LPERT_CLDDPTHDP`        | `RFRMIN(20)`           | Done? |
|P4: `LPERT_ICE_CLD_WGT`    | `RFRMIN(21)`            | Done? | 
|P5: `LPERT_ICENU`                  | `RFRMIN(9)`              | Pirkka, do extra diag | 
|P6: `LPERT_KGN_ACON`         | `RFRMIN(10)`            | Pirkka, do extra diag |
|P7: `LPERT_KGN_SBGR`         | `RFRMIN(11)`             | Pirkka, do extra diag |
|P8: `LPERT_RADGR`                | `RADGR`                    | Pirkka? do solar diag |
|P9: `LPERT_RADSN`                | `RADSN`                     | Pirkka? do solar diag |
|P10:`LPERT_RFAC_TWOC`     | `RFAC_TWO_COEF`  | Done? |
|P11:`LPERT_RZC_H`                | `RZC_H`                      | Done? |
|P12:`LPERT_RZL_INF`             | `RZL_INF`                    | Done? |
|(P13:`LPERT_RSWINHF`           | `RSWINHF`                 | ? )|
|(P14:`LPERT_RLWINHF`            | `RLWINHF`                  | ? )|
|P15:`LPERT_ALPHA`                | `ALPHA`                      | Pirkka, do extra diag |
|P16:`LPERT_RZNUC`               | `RZNUC`                     | Pirkka, do extra diag |
|P17:`LPERT_RZMFDRY`          | `RZMFDRY`                | ? |
|P18:`LPERT_RZMBCLOSURE`| `RZMBCLOSURE`      | ? |

Suggestions for settings for P15-P18:
| Perturbation    | Det. value    | CMPERT | Distribution |
| :-----------    | :----------- | :----------- | :------------ |
|P15:`LPERT_ALPHA`                 | 3      | 1.5 | uniform, offset=0.57 |
|P16:`LPERT_RZNUC`                |  3     | 0.6 | log-normal (mean)   |
|P17:`LPERT_RZMFDRY`           |  1     | 0.8  | log-normal (mean)    |
|P18:`LPERT_RZMBCLOSURE` |  0.35| 1.5 | log-normal (mean)    |
