### inputs\hwy\tolls.csv
This file needs to cover all combinations of highway vehicle classes and income segments.

37 rows and 86 columns: ``['facility_name', 'fac_index', 'tollbooth', 'tollseg', 'tolltype', 'useclass', 'tollea_daxh', 'tollam_daxh', 'tollmd_daxh', 'tollpm_daxh', 'tollev_daxh', 'tollea_dah', 'tollam_dah', 'tollmd_dah', 'tollpm_dah', 'tollev_dah', 'tollea_dam', 'tollam_dam', 'tollmd_dam', 'tollpm_dam', 'tollev_dam', 'tollea_dal', 'tollam_dal', 'tollmd_dal', 'tollpm_dal', 'tollev_dal', 'tollea_s2xh', 'tollam_s2xh', 'tollmd_s2xh', 'tollpm_s2xh', 'tollev_s2xh', 'tollea_s2h', 'tollam_s2h', 'tollmd_s2h', 'tollpm_s2h', 'tollev_s2h', 'tollea_s2m', 'tollam_s2m', 'tollmd_s2m', 'tollpm_s2m', 'tollev_s2m', 'tollea_s2l', 'tollam_s2l', 'tollmd_s2l', 'tollpm_s2l', 'tollev_s2l', 'tollea_s3xh', 'tollam_s3xh', 'tollmd_s3xh', 'tollpm_s3xh', 'tollev_s3xh', 'tollea_s3h', 'tollam_s3h', 'tollmd_s3h', 'tollpm_s3h', 'tollev_s3h', 'tollea_s3m', 'tollam_s3m', 'tollmd_s3m', 'tollpm_s3m', 'tollev_s3m', 'tollea_s3l', 'tollam_s3l', 'tollmd_s3l', 'tollpm_s3l', 'tollev_s3l', 'tollea_vsm', 'tollam_vsm', 'tollmd_vsm', 'tollpm_vsm', 'tollev_vsm', 'tollea_sml', 'tollam_sml', 'tollmd_sml', 'tollpm_sml', 'tollev_sml', 'tollea_med', 'tollam_med', 'tollmd_med', 'tollpm_med', 'tollev_med', 'tollea_lrg', 'tollam_lrg', 'tollmd_lrg', 'tollpm_lrg', 'tollev_lrg']``


### inputs\hwy\tolls_bridge.csv
This file needs to cover all combinations of highway vehicle classes and income segments.

16 rows and 86 columns: ``['facility_name', 'fac_index', 'tollbooth', 'tollseg', 'tolltype', 'useclass', 'tollea_daxh', 'tollam_daxh', 'tollmd_daxh', 'tollpm_daxh', 'tollev_daxh', 'tollea_dah', 'tollam_dah', 'tollmd_dah', 'tollpm_dah', 'tollev_dah', 'tollea_dam', 'tollam_dam', 'tollmd_dam', 'tollpm_dam', 'tollev_dam', 'tollea_dal', 'tollam_dal', 'tollmd_dal', 'tollpm_dal', 'tollev_dal', 'tollea_s2xh', 'tollam_s2xh', 'tollmd_s2xh', 'tollpm_s2xh', 'tollev_s2xh', 'tollea_s2h', 'tollam_s2h', 'tollmd_s2h', 'tollpm_s2h', 'tollev_s2h', 'tollea_s2m', 'tollam_s2m', 'tollmd_s2m', 'tollpm_s2m', 'tollev_s2m', 'tollea_s2l', 'tollam_s2l', 'tollmd_s2l', 'tollpm_s2l', 'tollev_s2l', 'tollea_s3xh', 'tollam_s3xh', 'tollmd_s3xh', 'tollpm_s3xh', 'tollev_s3xh', 'tollea_s3h', 'tollam_s3h', 'tollmd_s3h', 'tollpm_s3h', 'tollev_s3h', 'tollea_s3m', 'tollam_s3m', 'tollmd_s3m', 'tollpm_s3m', 'tollev_s3m', 'tollea_s3l', 'tollam_s3l', 'tollmd_s3l', 'tollpm_s3l', 'tollev_s3l', 'tollea_vsm', 'tollam_vsm', 'tollmd_vsm', 'tollpm_vsm', 'tollev_vsm', 'tollea_sml', 'tollam_sml', 'tollmd_sml', 'tollpm_sml', 'tollev_sml', 'tollea_med', 'tollam_med', 'tollmd_med', 'tollpm_med', 'tollev_med', 'tollea_lrg', 'tollam_lrg', 'tollmd_lrg', 'tollpm_lrg', 'tollev_lrg']``

### inputs\landuse\tazData.csv
This file needs to be identical with the CT-RAMP land use input file and contains only the internal zones.

3332 rows and 39 columns: ``['ZONE', 'DISTRICT', 'SD', 'COUNTY', 'TOTHH', 'HHPOP', 'TOTPOP', 'EMPRES', 'SFDU', 'MFDU', 'HHINCQ1', 'HHINCQ2', 'HHINCQ3', 'HHINCQ4', 'TOTACRE', 'RESACRE', 'CIACRE', 'SHPOP62P', 'TOTEMP', 'AGE0004', 'AGE0519', 'AGE2044', 'AGE4564', 'AGE65P', 'RETEMPN', 'FPSEMPN', 'HEREMPN', 'OTHEMPN', 'AGREMPN', 'MWTEMPN', 'PRKCST', 'OPRKCST', 'AREATYPE', 'HSENROLL', 'COLLFTE', 'COLLPTE', 'TOPOLOGY', 'TERMINAL', 'ZERO']``

### inputs\nonres\truckFF.csv
200 rows and 5 columns: ``['time', 'vsmtrk', 'smltrk', 'medtrk', 'lrgtrk']``

### inputs\nonres\truckkfact.omx
1 matrices, sized (3332, 3332)

### inputs\trn\fareMatrix.txt
3956 rows and 1 columns

### inputs\trn\fares.far
50 rows and 55 columns

### inputs\accessibility.csv
3332 rows; auto accessibility is zero when a zone is completely disconnected. In this case, this zone should not have any employment (check land use) or population (check popsyn), or else CT-RAMP will try to model trips on disconnected zones and crash. This file needs to be updated whenever skims are updated; any inconsistency could cause CT-RAMP to crash.

### skims\hwyskm{time_period}.omx
Contains COST, DIST, and TIME for highway assignment classes (truck classes + highway vehicle classes x income segments). COST/DIST/TIME cannot contain zeros, and take the value of 1e6 for disconnected zones.

### skims\trnskm{time_period}_{mode}.omx
To be filled out