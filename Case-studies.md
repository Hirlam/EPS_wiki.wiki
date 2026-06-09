# Synoptic situation 

3 winter and 3 summer forecast cases are presented here with the purpose of trying to better understand what parameter perturbations are active during what kind of a synoptic flow situation. Second objective here was to check are the perturbations giving similar response in CY46 and CY49. The CY46 version used was h1.1.1 and for CY49 the then most recent dev-branch (end of 2024). The synoptic situations are presented through fields of 2m temperature (1st column), 2m relative humidity (2nd column), 10m wind speed (3rd column), and through an information packed 4th panel showing total cloud cover in shades of grey, liquid precipitation in cyan-blue-scales, snow precipitation in shades of yellow-green and finally graupel in shades of pink. Also the mean sea-level pressure contours are plotted in panels 1-3.

**Case #1:** Mostly clear skies throughout the forecast range, 2025011112+48h

<img width="1200" height="300" alt="2025011112" src="https://github.com/user-attachments/assets/d8333501-4d39-4ad3-9efd-eea100af2988" />


**Case #2:** 2025012112+48h, mostly overcast, extended period of snowfall and mixed phase precipitation 

<img width="1200" height="300" alt="2025012112" src="https://github.com/user-attachments/assets/6e9f569f-e47e-485e-8ad8-e1afc13245f5" />


**Case #3:** Mixed, heavy snowfall, 2025012912+48h

<img width="1200" height="300" alt="2025012912" src="https://github.com/user-attachments/assets/70057d3e-badb-4c17-92b0-779c4a33e7a4" />


**Case #4:** Front moving through, wet, 2025060612+48h

<img width="1200" height="300" alt="2025060612" src="https://github.com/user-attachments/assets/7ac310aa-7b47-4cc8-8d6d-e43eb0c470b9" />


**Case #5:** Clear skies, heat wave, 2025071812+48h

<img width="1200" height="300" alt="2025071812" src="https://github.com/user-attachments/assets/1ccfbbbb-e959-46cb-9433-a31dbaaf383c" />


**Case #6:** Day-time small-scale convective activity over large area, heat wave, 2025072412+48h

<img width="1200" height="300" alt="2025072412" src="https://github.com/user-attachments/assets/d058ff94-b13b-4f68-9e8d-8fb67cf5de8b" />


# Verification one perturbation at a time, CY46 vs CY49

In the following, verification against point observations is presented. Note that the verification for CY49 for P15 and P16 was done in a model version where these perturbations were mistakenly removed from the code altogether, and the spread is therefore zero.

## Spread winter

### Low-level cloud cover

For all three cases, P11 (RZC_H) seems to be the most active after an initial spin-up. P1 (VSIGQSAT) for some curious reason induces a lot of spread in the initialization period of the model and then falls to be the 2nd most active perturbation. Some variation exists in some parameters depending on the synoptic situation: P16 (RZMBCLOSURE) is as active as P11 for the 1st case of mostly clear skies, but not too active during the latter 2 dates.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQD64H_VANZHQbOq7kvy8PjLAacRMVv-6u3CAnbtSGryzaU?e=4E2g0p)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDnOJS9MeyRT4noUyoZwrndAZ_t_8eSqtm1Sq9NGHGOWjI?e=GeZckp)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCwmbagIpqEQ6E-WYXzGAoyAdrcRWRcD_8h17fIHmv95fw?e=sw390M)


### Total cloud cover

The results valid for low-level cloud cover are quite identical here.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDbxEQRc_b7SZbjjOrco7eKAedBj_4B5c4xnEjHRlI6PyA?e=GRf4D1)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCh92OTwLSiT52FCC3pbM_IAQKzFeGxiohrW19EPBi9pAM?e=3YsQ9h)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCWeChiIOC6TqmO4l0cUh8NAaM3ZvsOMx5J3OuZnVVADtw?e=AX2fNV)


### Cloud base height

Most perturbations seem to be able to introduce some variance into cloud base height. For the 1st date, P1, P11, P15 (RZMFDRY) and P16 produce almost equal amount of spread. But, also P4, P5, P10, P12, P17 and P18 are active. For the 2nd date, P1, P4 and P11 are the most active, but also P12, P13, P17 and P18 are able to produce relatively much spread. For the 3rd date, P1 and P11 are clearly more active than the others. Of notice is that perturbations to P6, P9 and P14 that have not shown too much spread for any other fields are able to produce some here.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQB9GVmxSFrARqmJ0vi-FKPnAZWWDaFeCKB-kEeNm3PLDTI?e=Fd1umn)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDCXvNl9gffRYCXnJrbIH0ZAUFTxMi65YAlNVrcMFATDzE?e=cMUEXH)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDCOR_4BGuCTam-a6KZ28HrAd6iKmULZh9BEjDPx2ucsNs?e=8clyfC)


### Precipitation
Although spread of precipitation is not the best thing to look at, it is used here as an indicator what might be happening in the ensembles.

We can see here a lot of differences between the synoptic situation: For the 1st case where the precipitation is mostly happening in the Norwegian mountains and over the Baltics in a very mixed phase, P18 (VTERM) is most active in generating perturbations and many of the other parameters are active as well. For the 2nd case with a long-lasting stratiform looking light precipitation situation, P5 (ICENU), P11, P13 in CY49 (ALPHAC2) and P18 are quite equally active. Also P16 (RZMBCLOSURE) and P17 (SLWIND) are able to produce more spread later in the forecast. For the heavy snowing event (3rd date), P11 is dominating, but P16 and P18 are also relatively active here.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAtV-cVg56nTJDwVLG4Z6XwATFw1DLK9yCmnZtCrJjzFy4?e=PLhUvH)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAJSUAPQNMASY6_d5cEO6wwAVYJYA5Q6TZH4WqRHSMB_PY?e=tt8WPp)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCQ5-jZkyitSpK8XMRAlMRAAeZZRHv33iREPAzoCOy1gjs?e=ByST5y)


### 2m temperature
P11 very dominant.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCkEf9UyspyTJJS9blxe9qLAa9YXwH3dthKia1zDV8gtq4?e=JaUJQn)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCJGFTovtqwS6WXZJ_xFTzfAU9Zqil26ekUk4fTI8wb87A?e=YYcVA7)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCKy-VZEchTR4BT28Qdg9FMAeBP_AjX_XSpO_-vaFtStds?e=bN8dH2)

### 2m dew point temperature

P11 dominating.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQApzNuYkwn6TYHXCdLkc3sVARS1iPD4_nhzCOcmjtTlsHQ?e=eWrlje)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAAmSVanSg-TIXy7mx4W2I7Ae9eHSHT1JKo9QYdSiXjuMQ?e=pIegCB)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAtNQr2rrYvR51GBQ6MuCrHAVcEowgpBwNO2Kom5yLPhYY?e=stTaEu)


### 10m wind speed

P11 is very dominant here.

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQD6dillsyTxQZZCtg7IvYLZAVu1RYqRkw4NzoHxEH4uBTI?e=PQDqyu)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQB0vh4XbyPoQp80Xd_2bdLYAbiKlh8lqT44YGXVRHYNc1g?e=sVFErt)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCzNEPN2c_BTZ0XKNF-tyZmATMdFjh5B2g6n3BxcYedtlQ?e=tXuQhx)


### Mean sea-level pressure

As expected, perturbations to the dynamics (P17; SLWIND) is able to produce a lot of spread here. Interestingly, especially for the 2nd date, P11 is giving similar impact as P17. There is also a noticeable difference between the two cycles for P17 in the 3rd date (snow storm).

[11th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQBKJJd6OnQCSZbL2KuNQXLFAZ6bW3iiPzLrldRILJHVDA8?e=U2aLum)

[21st Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAfXndR6iLpTrVARolDsSQtAe3afQct7ycQAxPkXgNydbo?e=lJYJsV)

[29th Jan](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQBIe780JhbsS6ziL6sqJbKzAZiBHnpnTVYNbUZdk0zoYz0?e=NkKdwV)


## Spread summer

### Low-level cloud cover
Date 4, most active: P1, P3, P11, P12, P13, P15, P16 and P17. Also, all the rest are active in quite similar amounts to each other.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQBe1iJF8JRuQKzay0DReKtiAeha-vLW6HLSZyGBSQAH7CU?e=PYcp0p)

Date 5, quite similar to date 4.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCtKNPJ0yLySrpZDtk1czy0AQBnoZRL8PQNi0YC8XpNr0c?e=RFZ8Tx)

Date 6, noticeably different case, particularly because P1 and P11 are not that active here. P3 and P16 most active.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDnE6VWxeoxRL5K_4f4gcEFAR4E6OogPyIlZIHV3eJDAAY?e=zEDblt)

### Total cloud cover
Date 4, quite similar to low-cloud cover with the exception that P1 and P16 don't stick out as much. Also P1 is much less active in the beginning as before.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQB8ume4N01WQbjSDAUrNEszAS0RF7SZHiavbJ5iVD3amyY?e=6DrfPV)

Date 5, quite similar to date 4.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQC__NImG-PAT6CvbRng9C9tAXBbjPPcqNYyWnnG3aXxi0w?e=c69mYO)

Date 6, quite similar to date 5.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQBtsVRq2LHYRb4R2X4nE5cxAT9N7CNVi6pcO8PYroZmUIE?e=mxgZEs)


### Cloud base height
Date 4, P3 and P16 most active, followed by P1, P11, P12 and P15. P16 and P17 are also able to produce quite a lot spread later in the forecast.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCLuGBgIZ6yTIPfeZc_N3k5ARzrCoPXC8b_gofRzekTMQA?e=o3CgVP)

Date 5, most active: P1, P3, P11, P12, P13, P15 and P16. Also, all the rest are active in quite similar amounts to each other.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDsiW7vbnD7RbT5blFq8l8qARgwoUa3FYROZQEh6K75r3o?e=SGOPRp)

Date 6, quite similar to previous date.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQA93GUCVG9BQI7KK-pdKzcBAd0RrtQfEW2xn4E4QB4Hxek?e=H4dYij)

### Precipitation (6h accum)
Date 4, most active: P1, P3, P11, P12, P15 and P16. Closely followed by P17 and P18.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAqTFfrhSwTQbL59Mz5Jd33AWf47QStFkjfuYsV_UnGrco?e=AUh3pu)

Date 5, most active: P3 and P12. Followed by P1, P11 and P15. Also active P6, P13, P16 and P18.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAqv3zeyNieSYKaWSKPHEbJATv173iLepk15fKw9trj4Mk?e=eah83x)

Date 6, most active: P3 and P12. Followed by P1, P11 and P15. Also active P6, P13, P16 and P18.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCimLhWvRK5Q5L3Yd1AiP5WAVM18ITxjhWU4Ir425l8yo0?e=kJu3dA)


### 2m temperature
Date 4, dominated by P11. P3 also quite strong.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDjUfIAPwK3Ra-_TVs-vjIeAQsen4nwUFXXXIwd-VHZZIk?e=Ljw5hR)

Date 5, P12 producing the most spread in the shorter forecasts, then dominated by P11. 
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDwrjIFeZPtQ4L7HKMYRmKbAWh-Y-gfCd-J2Festk8VT3I?e=UFLTvN)

Date 6, P3 producing the most spread n the shorter forecasts. P3 in the medium range.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQD_6kR2o8ksTKhMujNcC4DyAV1vNljWMmr7NI4Ub0TXdgk?e=bgZcQo)

### 2m dew point temperature
Date 4, P11 followed by P3.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDO3yXdYGwhS7yUfgztccG7Af5-SiVP5aFcRHlHAjzgyIE?e=PslObG)

Date 5, P11 dominating.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQBHU7Sy-Hf5QY3WtTcD9RXmAdC1U5hBaiidkrZvVYv-WNs?e=7Uc1ZN)

Date 6, P11 dominating.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQC_Nvi-eHKFT6q5J8MubtoHASQeA3JuiT6azpXr5p255Cc?e=kXUfXt)

### 10m wind speed
Date 4, P11 most active. Followed by P3 and P17. P12, P15, P16 and P18 also close.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCH0CjwR0arQaUQwsy0SF-hAUQz8IBVzoY5-G2i6hzazgQ?e=Gjc0lq)

Date 5, P11 most active. Quite similar to date 4.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCxZnoUn2A8SZOWEPL3oIK5AU-j7Okp1eq_F4402A8Mtxo?e=lG1RLd)

Date 6, P3, P11, P15 and P16 quite close. Also P18. P17 active towards the end of the forecast.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQCU9O827CxqR6Qsae7XeF9KAcWF_djt0ZysC_aIOkAMf2E?e=4vh25c)

### Mean sea-level pressure
Date 4, big difference between full set of SPP here originating from differences between the cycles in P17. In CY49 P17 more active, could be just difference in the predicted synoptic evolution? In any case, P17 dominating with smaller contributions from the rest.
[6th Jun](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQDLz7w7iH-WSJ5Avgp9_wj0AUOQ_figi1a02qhr3EMsr5E?e=2K3zd4)

Date 5, most parameters active, a large initial jump in the spread. P17 on equal terms with P1, P3, P11, P12, P13 and P15.
[18th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAL7AjVhviBR47AW2pwi0qfAdWjIYkzVhTG5yHpt4bs6qo?e=pF9nID)

Date 6, P17 slightly more active than P3, P11, P12, P15 and P16.
[24th Jul](https://fmi100-my.sharepoint.com/:i:/g/personal/pirkka_ollinaho_fmi_fi/IQAES6Xtt1LWSogvv7qgRYnEATC22dLwEsGGTPfdFu_nqNk?e=bZLLHh)

## Bias
To be finished; below is a tar-package containing similar figures of bias for each date. These need to be improved as they do not now show the control member bias. Need instructions from Andrew on how to do this so this will be updated after the summer. The point here is to check that is the increased spread coming from large bias deviations or not, and if the member biases are "well behaving" and centering around the control forecast.
[tgz](https://fmi100-my.sharepoint.com/:u:/g/personal/pirkka_ollinaho_fmi_fi/IQCjKjhHLasqT5viqNzq1diUATmLifEWerhy86ixmxcyRxo?e=nquNbf)

The largest deviations found in the biases was in the MSLP for SLWIND, shown below. Interestingly, SLWIND in CY49 seems to have the ensemble cluster closer in the winter cases, but increases the spread in bias for the 6th of June case.

**Winter:**
<img width="1200" height="800" alt="verif_Pmsl_2025011112__all_bias" src="https://github.com/user-attachments/assets/5fb1e02c-6cb7-4783-92ce-106495eef0c4" />

**Summer:**
<img width="1200" height="800" alt="verif_Pmsl_2025060612__all_bias" src="https://github.com/user-attachments/assets/c2754b22-b8b0-48b4-a141-38b1f0eb4cac" />

Also, to showcase that this spread in bias is depended on the synoptic situation:

<img width="1200" height="800" alt="verif_Pmsl_2025072412__all_bias" src="https://github.com/user-attachments/assets/19aa2bfd-9b3a-4dfa-9e82-b2d635e41d0a" />

# Verification of MEPS physics and 91-levels with 19SPP and full EPS system

The same dates were used to check differences between Harmonie CY46h1.1.2 that is almost identical to the version that most SPP tests were run and MEPS physics configuration planned for running CY46 in MEPS_preop. The relevant physics switches are: 

* 'LMIXUV'      => '.TRUE.',        #  Activate effects of momentum mixing in the m´boundary-layer in the shallow convection scheme 
* 'LTOTPRECL'   => '.TRUE.',        # effects of adding (advecting) evaporation from precipitation in the shallow convection scheme 
* 'LSCAWAREMF'  => '.TRUE.',        # activate scale awarness in the shallow convection (the scheme addapts -> deactivates exponentially for higher horizontal resolution)
* 'LWTHRESHMOIST'  => '.TRUE.',        # deactivate moist convection parameterization when ortogonal (vertical velocity) is high (idication for resolved convection by model)
* 'LSUBEVAP'  => '.TRUE.',                # deactivate moist convection parameterization when subgrid evaporation exists  (idication for precipitation in model)
* 'LDRYMFREDUC'  => '.TRUE.',     # reduce the dry convection parameterization when above is met 

In addition, the MEPS-setup is ran with 91 vertical levels.

## Verification results

The two setup display very similar spread and RMSE characteristics for all 6 case studies. Below is an example of cloud base height for one winter and one summer date.

<img width="1200" height="600" alt="verif_Cbase_2025011112_cy46_uwc_def model cy46_meps_preop" src="https://github.com/user-attachments/assets/4d6cbf4b-ae9d-4ba4-baa8-2b47d5b5aa4a" />

<img width="1200" height="600" alt="verif_Cbase_2025072412_cy46_uwc_def model cy46_meps_preop" src="https://github.com/user-attachments/assets/514a419d-ec15-4c7b-aa80-65290c7872ac" />

## 2D maps of spread
Taking a look at the spatial patterns of spread for precipitation (upper row) and low-level cloud cover (bottom row), similarly to the verification results the two CY46 setups are producing quite identical results. As probably expected, comparing these to the current operational MEPS running with CY43 (rightmost column), the differences are much more visible. Note that for the MEPS maps, the precip also contains solid state precipitation and for the cloud cover the shown field is likely total cloud cover instead of low-level. Likely because the field fetched from the thredds-archive fields is low-level cloud cover but the difference to the two CY46 runs is very substantial.

<img width="1200" height="500" alt="meps_sd_2025072412+24" src="https://github.com/user-attachments/assets/e62ddb39-4ee2-4e0a-9b2b-a2b71a72fb68" />

The only notable difference between the two CY46 setups seems to be for precipitation in graupel form. The below figure shows spread for the three different precipitation phases (rain, snow and graupel) for the two CY46 setups (upper row UWC setup; lower row MEPS setup). My assumption is that MEPS setup has more graup phase precipitation present and has more spread because of that.

<img width="1200" height="500" alt="meps_sd_phase_2025012112+24" src="https://github.com/user-attachments/assets/5164fd83-a598-4ead-9882-e8a7829a721f" />

## Conclusion
Running CY46 with 91-levels and MEPS physics configuration results in pretty much the same results as running CY46 h1.1.2 with default "UWC" setup.
