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