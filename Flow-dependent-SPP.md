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



### Parameters to test

| Perturbation    | Perturbs    | Action | Recommended settings |
| :-----------    | :----------- | :----------- |:----------- |
|P1: `LPERT_PSIGQSAT`            | `VSIGQSAT`             | In operations | |
|P3: `LPERT_CLDDPTHDP`        | `RFRMIN(20)`           | In operations | |
|P4: `LPERT_ICE_CLD_WGT`    | `RFRMIN(21)`            | In operations | |
|P5: `LPERT_ICENU`                  | `RFRMIN(9)`              | Pirkka, extra diagnostics| |
|P6: `LPERT_KGN_ACON`         | `RFRMIN(10)`            |Pirkka, extra diagnostics | |
|P7: `LPERT_KGN_SBGR`         | `RFRMIN(11)`             |  | |
|P8: `LPERT_RADGR`                | `RADGR`                    | | |
|P9: `LPERT_RADSN`                | `RADSN`                     | | |
|P10:`LPERT_RFAC_TWOC`     | `RFAC_TWO_COEF`  | | |
|P11:`LPERT_RZC_H`                | `RZC_H`                      | In operations | |
|P12:`LPERT_RZL_INF`             | `RZL_INF`                    | In operations | |
|(P13:`LPERT_RSWINHF`           | `RSWINHF`                 | ? )| |
|(P14:`LPERT_RLWINHF`            | `RLWINHF`                  | ? )| |
|P15:`LPERT_ALPHA`                | `ALPHA`                      | Sverre/Inger-Lise| |
|P16:`LPERT_RZNUC`               | `RZNUC`                     | Sverre/Inger-Lise| |
|P17:`LPERT_RZMFDRY`          | `RZMFDRY`                | Karoliina |CMPERT1=0.8 (logmean), CMPERT1=0.8 (uniform), CMPERT2=1.2 (logmean), TAU_XLCOR=10800s_50000m (logmean) |
|P18:`LPERT_RZMBCLOSURE`| `RZMBCLOSURE`      | Janne | |
|P19:`LPERT_SLWIND`| `V(M)` | Alan/Inger-Lise| |