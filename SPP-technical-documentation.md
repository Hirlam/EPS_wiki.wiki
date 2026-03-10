Starting a technical documentation listing under which physics switches the SPP perturbations are run.

***
1. ALPHAC2 + RZNUC
* CMICRO=='ICE3' 
* PHYEX%PARAM_ICEN%LRED==.FALSE.
* OSEDIC .OR. OCND2
* Additionally, not used if neither of these conditions is fullfilled:
IF(PRCS(JIJ,JK) > ZRTMIN(2) .AND. PRCT(JIJ,JK) > ZRTMIN(2)) THEN
...
IF ( ZQP(JIJ) > ZRTMIN(2) ) THEN
...

***

For a full detailed SPP workflow, see the google doc:
https://docs.google.com/document/d/1AFmLsPXPpLIzQjw8CCjPra-ph8atkLiaYo8JbFhpfCo/edit?usp=sharing

SSP workflow for (ZRC_H, RZL_INF, ZFAC_TWO_COEF, RZMFDRY, RMBCLOSURE, CLDDPTHDP) is also here https://docs.google.com/document/d/1dQTX7cU5hcX8MZNmPV1y8URvbgerOwE_Ub_S1Fq4PaY/edit?tab=t.0