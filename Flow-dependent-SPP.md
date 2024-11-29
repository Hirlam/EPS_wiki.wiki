### Background info
A version of the flow dependent scaling developed by Keresturi & Wastl (2022,2023) has been implemented. It uses the total cloud cover or TKE as a weighting factor to further scale the amplitude of the perturbations.  The scheme is activated by setting `LSPP_FLOWD=.TRUE.` in `NAMSPP`.  For the HARMONIE-AROME SPP parameters the following association to the weighting fields is done:
 * Cloud cover (radiation):  RADGR, RADSN, RSWINHF, RLWINHF
 * Cloud cover (micro physics):  RFAC_TWOC, PSIGQSAT, ICE_CLD_WGT, ICENU, KGN_ACON, KGN_SBGR, ALPHA, RZNUC
 * TKE (shallow convection): RZC_H, RZL_INF, CLDDPTHDP, RZMBCLOSURE, RZMFDRY

For the diagnostics switching on the flow dependency has the implication that the fields stored in the `SNNNSPP_PATTERN` are structured like
 * Raw pattern: 3N-2
 * Perturbed pattern: 3N-1
 * Weighting field: 3N

The performance of the flow dependent scheme for HARMONIE-AROME still has to be validated. For details the original implementation and its performance see 
* Endi Keresturi, 2022: Flow dependent SPP perturbations for C-LAEF. Report on stay at ZAMG, 17/10~28/10, 2022, Vienna, Austria, https://www.rclace.eu/media/files/Predictability/2022/Report_endy_2022.pdf
* Endi Keresturi, 2023: Flow dependent SPP perturbations for C-LAEF. Report on stay at GeoSphere Austria, 09/10~03/11, 2023, Vienna, Austria, https://www.rclace.eu/media/files/Predictability/2023/LACEstay2023_Endi_Keresturi_report.pdf


### Model
Version in use:
https://github.com/uandrae/Harmonie/tree/dev-CY46h1_spp_tuning_fd

From **ecf/config_exp.h** set **SPP_FLOWD = yes**.

From **nam/harmonie_namelists.pm** set **SPPNAM-parameters**.

### Verification
For verification you might want to include the control member (remember to rename the files)
The vfld files can be found here: **/hpcperm/fai/vfld_control_spp_tuning_fix_SP** 

Observations in sqlite format are here: **/hpcperm/fai/OBSTABLE**

### Tuning the weighting
The default max value of Flow dependent pattern is set to 3: ([src/arpifs/phys_dmn/apl_arome.F90](https://github.com/Hirlam/Harmonie/pull/1107/files#diff-5737efe402458717d7ffb86a3516361eae8b2609cc78ada961bee159f47c488a))

`    ! Weights above 3, set to 3`

`    WHERE (ZSPP_WEIGHTS(:) > 3.0_JPRB) ZSPP_WEIGHTS(:) = 3.0_JPRB`

`    CALL SET_SPP_WEIGHTS(ZSPP_ALL%YSPP_CLOUD_WEIGHTS,KIDIA,KFDIA,ZSPP_WEIGHTS)`

The patterns are applied in following order: ([src/arpifs/phys_dmn/apl_arome.F90](https://github.com/Hirlam/Harmonie/pull/1107/files#diff-8b1ff30805f5b6df54b1f8043dc6a19c9c95843400217d135df387aca77849e0))

` ! Apply perturbation`       `ZPATTERN(JK) = TSPP%PGP2DSPP(JK)*TSPP%FD_WEIGHTS(JK)`

At the moment the parameters are divided into three categories: Radiation, Condensation and TKE.


### Parameters to test
(See more on: https://github.com/Hirlam/Harmonie/blob/dev-CY46h1/nam/harmonie_namelists.pm)

| Perturbation    | Perturbs    | Action | CMPERT | CLIP|
| :-----------    | :----------- | :----------- |:----------- |:---------|
|P1: `LPERT_PSIGQSAT`       | `VSIGQSAT`             | Karoliina| 0.6|-| 
|P3: `LPERT_CLDDPTHDP`      | `RFRMIN(20)`           |          | 0.6|-|
|P4: `LPERT_ICE_CLD_WGT`    | `RFRMIN(21)`           |          | 1.2|0.,5|
|P5: `LPERT_ICENU`          | `RFRMIN(9)`            |Karoliina | 0.1|-|
|P6: `LPERT_KGN_ACON`       | `RFRMIN(10)`           |Karoliina | 0.1|-|
|P7: `LPERT_KGN_SBGR`       | `RFRMIN(11)`           |          | 0.1|0.,1.|
|P8: `LPERT_RADGR`          | `RADGR`                |          | ||
|P9: `LPERT_RADSN`          | `RADSN`                |          | ||
|P10:`LPERT_RFAC_TWOC`      | `RFAC_TWO_COEF`        |          | ||
|P11:`LPERT_RZC_H`          | `RZC_H`                |          | 1.05|0.,5|
|P12:`LPERT_RZL_INF`        | `RZL_INF`              |          | ||
|(P13:`LPERT_RSWINHF`       | `RSWINHF`              |          | ||
|(P14:`LPERT_RLWINHF`       | `RLWINHF`              |          | ||
|P15:`LPERT_ALPHA`          | `ALPHA`                |          | ||
|P16:`LPERT_RZNUC`          | `RZNUC`                |          | ||
|P17:`LPERT_RZMFDRY`        | `RZMFDRY`              |          | ||
|P18:`LPERT_RZMBCLOSURE`    | `RZMBCLOSURE`          |          | ||
|P19:`LPERT_SLWIND`         | `V(M)`                 |          | ||