### Introduction

A special setup/experiment has been created to speed up the SPP parameter tests. It runs in single precision. Only SPP perturbations are on, everything else is the same between the members (also the boundaries). This is to test and tune the individual SPP parameters. The control (for the two chosen periods and the MetCoOpB domain) have been run beforehand, and this special setup uses this control and only run the members, with no need for running assimilation and only running the 12 UTC cycle, which speeds up considerably. Note that in config_exp.h you should have USE_ARCUS=yes, even though ARCUS is not actually used (so you don't need to have access to ARCUS to be able to use this setup). The boundary data is stored on disk and the experiment is set up to read these for the two periods. 

The two periods are as mentioned in **"Test periods": 7-21 July 2022 and 14-28 February 2023.** 
(Only for Radiation parameters suggested by Karl-Ivar: 14-28 April 2024 and 5 -19  September 2024)

Step-by-step to set up the experiment in your hm_home catalog:

1. copy experiment ~fai/hm_home/spp_tuning_fix_SP to your hm_home catalog and give it an appropriate name: cp -R ~fai/hm_home/spp_tuning_fix_SP/* my_exp/.
2. Do your experiment specific SPP changes in nam/harmonie_namelists.pm
3. Start your experiment with "start" (we do a cold start for this type of experiments). Start your experiment from 12UTC.

See "Parameters to test" for the parameters we would like to have tuned, and add your name next to the one you chose to work with. We have some cy43 results to build on: https://hirlam.org/trac/wiki/HarmonieSystemDocumentation/EPS/Explist_SPP_cy43

### Verification

For verification you might want to include the **control member**. The vfld files can be found here: **/hpcperm/fai/vfld_control_spp_tuning_fix_SP**

(They come from the experiment spp_tuning_ref_fix_SP and are renamed)

**Observations** in sqlite format are here: **/hpcperm/fai/OBSTABLE**


### Test periods

Test periods (suggested by Karl-Ivar):
Summer: 7-21 July 2022. Reason: 10-17 July there were problems with showers over the southern parts of the MetCoOp domain. Around 21st an extreme heatwave in the southern part of the MetCoOp domain.  

Winter: 14 - 28 February 2023. A period with changing weather, both cold and mild.

### Recommended settings cy46 after tuning exercise ###
XLCOR=200000. and TAU_SPP=43200.
| Perturbation  | Distribution | Offset | CMPERT   | Clipping     | Notes                 |
| :--------     | :-------- | :-------- |:-------- |:------- |:-------
|P1 PSIGQSAT    | lognormal |           | 0.25     |              |                       | 
|P3 CLDDPTHDP   | uniform   | 0.5       | 1.4      | 0. - 100000. |                       |
|P4 ICE_CLD_WGT | uniform   | 0.465     | 1.0      | 0.01 - 100.  |                       |
|P5 ICENU       | uniform   | 0.475     | 1.5      | 0. - 100000. | XLCOR=50000, TAU=10800|
|P6 KGN_ACON    | lognormal |           | 1.5      |              |                       |
|P7 KGN_SBGR    | lognormal |           | 0.3      | 0. - 1.      |                       |    
|P8 RADGR       | lognormal |           | 0.4      | 0. - 2.      |                       |
|P9 RADSN       | lognormal |           | 0.175    | 0. - 2.      |                       |
|P10 RFAC_TWOC  | uniform   | 0.45      | 0.9      | 0. - 100.    |                       |
|P11 RZC_H      | uniform   | 0.5       | 0.75     | 0.001 - 100. |                       |
|P12 RZL_INF    | lognormal |           | 0.33     |              | Correlated with RZC_H |
|P15 ALPHA      | uniform   | 0.57      | 1.5      | 0. - 100.    |                       |
|P16 RZNUC      | lognormal |           | 0.3      |              |                       |
|P17 RZMFDRY    | uniform   | 0.445     | 1.6      | 0. - 100.    |                       |
|P18 RZMBCLOSURE| uniform   | 0.5       | 1.3      | 0. - 100.    |                       |
|P19 SLWIND     | uniform   | 0.5       | 0.05     | -0.1 - 0.1   |                       |
|P20 VTERM      | uniform   | 0.41      | 1.4      | 0. - 1000000.|                       |
|P21 CV         | uniform   | 0.4       | 1.4      | 0. - 100.    | Surface               |
|P22 RSMIN      | uniform   | 0.4       | 1.4      | 0. - 100000. | Surface               |


### Retuned operational 5 parameter setup

* P1: `LPERT_PSIGQSAT`  – lognormal, cmpert 0.25
* P3: `LPERT_CLDDPTHDP` – uniform, offset 0.5, cmpert 1.4
* P4: `LPERT_ICE_CLD_WGT` – uniform, offset 0.475, cmpert 1.0
* P11:`LPERT_RZC_H` - uniform, offset 0.5, cmpert 0.8
* P12:`LPERT_RZL_INF` – lognormal, cmpert 0.35

The namelist entries are available on ATOS at:
/perm/fi3/hm_home/spp_sp_oper_retune2/nam/harmonie_namelists.pm

[Verification results](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EVIZuCYfLhNEpW7v0g4ucdEBRruHN9OHw55vAHSSXYm6EA?e=6hOuK4)

### Parameters to test

| Perturbation    | Perturbs    | Action | Tests performed |Recommended settings | 
| :--------    | :-------- | :-------- |:-------- |:------- 
|P1: `LPERT_PSIGQSAT`            | `VSIGQSAT`             | In operations | [P1 tests](https://docs.google.com/presentation/d/1Ye7SJ0SVwBxmRPycWjQfXaHEN2nlUn7HMvyflunB3yE/edit?usp=sharing)| Lognormal CMPERT=0.3| 
|P3: `LPERT_CLDDPTHDP`        | `RFRMIN(20)`           | In operations | [P3 retuning tests](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EbRF3Pm1yJJFt1Ki87iKGyABid_8UcYlkzNcNreZXL57VQ?e=ofYn1V) || 
|P4: `LPERT_ICE_CLD_WGT`    | `RFRMIN(21)`            | In operations | [P4 retuning tests](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EYUqoOnnSyxLrv0WkAIQc5ABdvN0qO3Owre64Ac9w3kLIg?e=WgJsGH) || 
|P5: `LPERT_ICENU`                  | `RFRMIN(9)`              | Pirkka, extra diagnostics| [I-L tests](https://docs.google.com/presentation/d/1ZqPrEBg5QFHT_4Eiu76tC1SZqN_-LZ_UZaQ14xXi_R8/edit?usp=sharing) || 
|P6: `LPERT_KGN_ACON`         | `RFRMIN(10)`            |Pirkka, extra diagnostics | || 
|P7: `LPERT_KGN_SBGR`         | `RFRMIN(11)`             | Karoliina | CMPERT1=0.3 (logmean), CMPERT1=0.9 (uniform), CMPERT1_U_C = uniform with Clip 0-1, CMPERT1_L_C = logmean with Clip 0-1, CMPERT1=0.9 (uniform) Off=0.35 with Clip 0-1| **By Karl-Ivar we need clipping = 1** **Recommend: logmean, with CMPERT=0.3 and Clip 0-1** [Results](https://docs.google.com/presentation/d/1ZOROGkjQM1KHeWyUVTqCqzKEr2BdHcY94B9GGznvmUY/edit#slide=id.g33a21318875_0_41)| 
|P8: `LPERT_RADGR`                | `RADGR`                    | Karoliina | CMPERT1=0.4 (logmean), CMPERT1=1.2 (uniform) with Offset=0.75|[Results](https://docs.google.com/presentation/d/1GhSkjjDfm1Nm4Ndbt3F_p2kEW3K9m-NQXeqW7WnMsjI/edit?usp=sharing) [Radiation verif](https://docs.google.com/presentation/d/1Hkg0ggNwC7nUJKepLhXSqEmABhNwVmdms6U9h5_dLyw/edit?usp=sharing)| 
|P9: `LPERT_RADSN`                | `RADSN`                     | Janne & Karoliina | Logmean => CMPERT=0.35 + Clip 0-2, TAU_XLCOR => CMPERT=2 + Clip 0-2, Uniform => CMPETR=2 + Clip 0-2 |[Results](https://docs.google.com/presentation/d/1gZHOVE-dtGurxjxYhm0rqCyuo1ByTjkYPvAyJQxeY3c/edit?usp=sharing) **[Final Results](https://docs.google.com/presentation/d/138EdSVAMpxNfOMEp5O8i_8kqwnzEsLJO2HkKp1q7euI/edit?usp=sharing)**| 
|P10:`LPERT_RFAC_TWOC`     | `RFAC_TWO_COEF`  | Karoliina | CMPERT1=0.3 (logmean), CMPERT1=0.9 (uniform), CMPERT1_Off045= 0.9(uniform) + Offset = 0.45 |Active more during summer and only for cloud parameters. **Recommend: Uniform dist. CMPERT=0.9 with offset=0.45** [Results](https://drive.google.com/file/d/1Rl9Z4_lQu1TDTUcM_DGBBYd9-3ULZ1dI/view?usp=sharing)| 
|P11:`LPERT_RZC_H`                | `RZC_H`                      | In operations | [P11 retuning tests](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EbsiRn7traROt26PL_YehFYBziFwYI-s5VPDQ8TSsrbpWw?e=zK82Vm) || 
|P12:`LPERT_RZL_INF`             | `RZL_INF`                    | In operations | [P12 retuning tests](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EWoA8e-rRHNMnzRLL-ZzDD8BspI_cjeO3WBEBTlmLS3E5w?e=dQ4xHc) || 
|(P13:`LPERT_RSWINHF`           | `RSWINHF`                 | ? )| || 
|(P14:`LPERT_RLWINHF`            | `RLWINHF`                  | ? )| || 
|P15:`LPERT_ALPHA`                | `ALPHA`                      | Sverre/Inger-Lise| [P15 tests ](https://docs.google.com/presentation/d/1IsKm3mfY7nnK7N_LuWJ46-lKdr7bj5-taQd1pZ1yjRM/edit?usp=sharing), [Update](https://docs.google.com/presentation/d/1ZqPrEBg5QFHT_4Eiu76tC1SZqN_-LZ_UZaQ14xXi_R8/edit?usp=sharing) | Uniform distr. CMPERT=1.5, offset 0.57 | 
|P16:`LPERT_RZNUC`               | `RZNUC`                     | Sverre/Inger-Lise| [P16 tests](https://docs.google.com/presentation/d/1vVYYKlOBqcAGHW_zMQUXnj6CExJ4OG450b9vo8na49Y/edit?usp=sharing) [Update](https://docs.google.com/presentation/d/1ZqPrEBg5QFHT_4Eiu76tC1SZqN_-LZ_UZaQ14xXi_R8/edit?usp=sharing) | Lognormal CMPERT=0.3 || 
|P17:`LPERT_RZMFDRY`          | `RZMFDRY`                | Karoliina |CMPERT1=0.8 (logmean), CMPERT1=0.8 (uniform), CMPERT2=1.2 (logmean), CMPERT2=4 (uniform) , TAU_XLCOR=10800s_50000m (logmean), CMPERT3=2 (uniform), CMPERT3_Offset0475=2 + offset=0.475 |Active only during summer. Affecting most parameters. Uniform dist better. Offset increase pit Ctot bias, but otherwise better. **Recommend: Uniform dist. with CMPERT=2 + offset=0.475** [Results](https://drive.google.com/file/d/1VfrMHviuq-Fj0uqJIK0dsb6rQb64FdrG/view?usp=sharing)| 
|P18:`LPERT_RZMBCLOSURE`| `RZMBCLOSURE`      | Janne |CMPERT1=1.5 (logmean), CMPERT1=1.5 (uniform), TAU_XLCOR=10800s_50000m (logmean, CMPERT2=6.0(uniform), CMPERT3=1.3(uniform)  | Affecting most cloud parameters. Uniform dist better. **Recommend: Uniform dist. with CMPERT=1.3, no offset.** [Results](https://drive.google.com/file/d/1s9VOTOgl4aMeqakaaw6XVamOU4BV1EY9/view?usp=sharing) | 
|P19:`LPERT_SLWIND`| `V(M)` | Alan/Inger-Lise/Xiaohui| CMPERT1=0.1, CMPERT=0.2, CMPERT=0.3, CMPERT=0.4 (all uniform with -0.1,0.1 clipping). Experiments CMPERT=0.3,0.4 redone with clipping set to -0.2,0.2. CMPERT=0.05,0.075,0.15 (uniform_offset=0.5, clip='-0.1,0.1') |[Alan results uploaded to shiny](https://shiny.hirlam.org/harpVis/). Experiment names SPP_P19_U01_O05_winter, SPP_P19_U02_O05_winter, SPP_P19_U03_O05_winter_clipping, SPP_P19_U04_O05_winter_clipping [Xiaohui results](https://brunnur.vedur.is/pub/xiaohui/P19-tuning-experiments.pdf)|

Suggestions for settings for P15-P18:
| Perturbation    | Det. value    | CMPERT | Distribution | Recommended settings after new tuning 
| :-----------    | :----------- | :----------- | :------------ | :------------ 
|P15:`LPERT_ALPHA`                 | 3      | 1.5 | uniform, offset=0.57 | | 
|P16:`LPERT_RZNUC`                |  3     | 0.6 | log-normal (mean)   | | 
|P17:`LPERT_RZMFDRY`           |  1     | 0.8  | log-normal (mean)    | 
|P18:`LPERT_RZMBCLOSURE` |  0.35| 1.5 | log-normal (mean)    | CMPERT=1.3, uniform, no offset | 

SPP perturbations in development phase (not in repository):
| Perturbation | Det. value | Description | Responsible |
| :-----------    | :----------- | :----------- | :------------ |
| P20: `LPERT_VTERM`  | 842 (XCR),  5.1 (XCS), 124 (XCG) | parameter in fall velocities of rain, snow and graupel (XCR, XCS, XCG) | Sibbo | 
| P21: `LPERT_RZNUC2` |    1     | parameter that controls the shape of the generalised gamma distribution used to compute the cloud droplet size distribution over sea | Inger-Lise |
| P22: `LPERT_ALPHA2` |     1    | parameter that controls the shape of the generalised gamma distribution used to compute the cloud droplet size distribution over land | Inger-Lise |

### A note on the most problematic field, cclow

Low-level cloud cover was the most tricky to get bias neutral of all the fields. My notes on why the final values for the distributions were chosen:

* P5 - tuned helps a bit, still a bit problematic for +9/12h and +21/24h
* P6 – smallish degradation +6h, improves +18
* P7 - ok(eish)
* P8 – smallish problem with +21/24h
* P9 - ok(eish)
* P10 - ok
* P11 – problematic for fc hours 6/9/12/18/21
* P12 – problematic for fc hours 9/12/18/21/24
* P17 – very problematic for fc hours 21/24, in part causes the single big outlier for +6-12h
* P18 – helps in pulling the ensemble towards control (increasing clouds) at 12/15/21/24
* P19 – ok 
* P20 – fc hours 18-24 most problematic

### Links to presentations with results after tuning is finished:

| Parameter    | Link      | Mostly affects (weather parameter)|
| :--------    | :-------- | :---------
|5SPP | [Verification](https://fmi100-my.sharepoint.com/:b:/g/personal/pirkka_ollinaho_fmi_fi/EVIZuCYfLhNEpW7v0g4ucdEBRruHN9OHw55vAHSSXYm6EA?e=6hOuK4)
 | | |
|P1: `LPERT_PSIGQSAT` | |  |
|P3: `LPERT_CLDDPTHDP` | | |
|P4: `LPERT_ICE_CLD_WGT` | | |
|P5: `LPERT_ICENU` | | |
|P6: `LPERT_KGN_ACON`   | | |
|P7: `LPERT_KGN_SBGR` | | |
|P8: `LPERT_RADGR` | | |
|P9: `LPERT_RADSN` |[Results](https://docs.google.com/presentation/d/138EdSVAMpxNfOMEp5O8i_8kqwnzEsLJO2HkKp1q7euI/edit?usp=sharing) |Cloud parameters|
|P10:`LPERT_RFAC_TWOC` | | |
|P11:`LPERT_RZC_H` | | |
|P12:`LPERT_RZL_INF`  | | |
|P15:`LPERT_ALPHA` | | |
|P16:`LPERT_RZNUC` | | |
|P17:`LPERT_RZMFDRY` | | |
|P18:`LPERT_RZMBCLOSURE` |[Results](https://drive.google.com/file/d/1s9VOTOgl4aMeqakaaw6XVamOU4BV1EY9/view?usp=sharing)  | Cloud parameters|
|P19:`LPERT_SLWIND` | | |
|P20: `LPERT_VTERM` | | |
|P21: `LPERT_RZNUC2` | | |
|P22: `LPERT_ALPHA2` | | |

### 5SPP + package
|Parameters|Package|Results|
| :--------    | :-------- | :---------
|5SPP + P8 + P9|Radiation|[Results](https://docs.google.com/presentation/d/1PaW2ep0dTzSMOcwtcvoq9FSjra3Pqhwhd8JTiChM1qc/edit?usp=sharing)|
|5SPP + P1 + P4 + P5 + P6 + P7|Microphysics 1| |
|5SPP + P15 + P16 + P20|Microphysics 2| |
|5SPP +  P3 + P17 + P18|Shallow convection | |
|5SPP + P10 + P11 + P12|Turbulence| |
|5SPP + P19 |Dynamics| |