When using validation service, the `/data-ingest/validate` endpoint requires a `POST` body.  This body can either be in JSON format (`Content-Type`: `application/json`) or in CSV format (`Content-Type`: `text/csv`).  HTTP `Content-Type` header is needed when sending the `POST` request.

## Keys and Headers
The data will have keys (if JSON format) or headers (if CSV format).  These keys and headers are specified under the **New Name Used** columns in [[FNS 742 Field Mappings]].

## Data Types
Each field is being checked against a specific data type.  Please refer to the [table schema](https://github.com/18F/usda-fns-ingest/blob/master/usda_fns_ingestor/usda_fns.json) for each field's data type.

### JSON
The data will be an array of a single object.  This can be saved in a file, and then pass to the endpoint for validation.  See [[REST API]] for details on how to do a POST request with this data.

#### Sample JSON POST body with valid data (the response will have no errors)
```json
[
  {
    "state_id": "CA",
    "type_sfa_private": 0,
    "school_year_from": 2016,
    "school_year_to": 2017,
    "S11A_non_rcci_schl": 17,
    "S11B_non_rcci_stud": 8747,
    "S12A_rcci_schl": 0,
    "S12B_rcci_stud": 0,
    "S12aA_rcci_day_schl": 0,
    "S12aB_rcci_day_stud": 0,
    "S12bA_rcci_non_day_schl": 0,
    "S12bB_rcci_non_day_stud": 0,
    "S21A_base_23_schl": 0,
    "S21B_base_23_stud": 0,
    "S22A_non_base_23_schl": 0,
    "S22B_non_base_23_stud": 0,
    "S22aB_non_base_23_free_stud": 0,
    "S22bB_non_base_23_rp_stud": 0,
    "S23A_cep_schl": 0,
    "S23B_cep_stud": 0,
    "S24A_alt_both_schl": 0,
    "S24B_alt_both_stud": 0,
    "S25A_alt_one_only_schl": 0,
    "S25B_alt_one_only_stud": 0,
    "S31_dc_not_required": 0,
    "S32B_dc_snap_stud": 2320,
    "S33B_dc_other_stud": 200,
    "S34B_free_snap_letter_stud": 0,
    "S41A_free_doc_apps": 39,
    "S41B_free_doc_stud": 49,
    "S42A_free_inc_apps": 406,
    "S42B_free_inc_stud": 685,
    "S43A_rp_inc_apps": 290,
    "S43B_rp_inc_stud": 505,
    "T1_tot_free": 3254,
    "T2_tot_rp": 505,
    "S51_exempt": 0,
    "S52_yes_by_verif": 1,
    "S52_yes_after_verif": 0,
    "S52_no_verif": 0,
    "S531_verif_type_standard": 1,
    "S532_verif_type_alt_1": 0,
    "S533_verif_type_alt_2": 0,
    "S54_error": 37,
    "S55_selected_apps": 23,
    "S56_no_verif_sfa": 1,
    "S57A_confirm_verf_apps": 0,
    "S57B_confirm_verf_stud": 0,
    "S58A1a_free_cat_r_nc_apps": 1,
    "S58A1b_free_cat_r_nc_stud": 1,
    "S58A2a_free_cat_r_rp_apps": 0,
    "S58A2b_free_cat_r_rp_stud": 0,
    "S58A3a_free_cat_r_paid_apps": 0,
    "S58A3b_free_cat_r_paid_stud": 0,
    "S58A4a_free_cat_n_paid_apps": 1,
    "S58A4b_free_cat_n_paid_stud": 3,
    "S58B1a_free_inc_r_nc_apps": 3,
    "S58B1b_free_inc_r_nc_stud": 5,
    "S58B2a_free_inc_r_rp_apps": 0,
    "S58B2b_free_inc_r_rp_stud": 0,
    "S58B3a_free_inc_r_paid_apps": 0,
    "S58B3b_free_inc_r_paid_stud": 0,
    "S58B4a_free_inc_n_paid_apps": 9,
    "S58B4b_free_inc_n_paid_stud": 17,
    "S58C1a_rp_r_nc_apps": 5,
    "S58C1b_rp_r_nc_stud": 9,
    "S58C2a_rp_r_free_apps": 0,
    "S58C2b_rp_r_free_stud": 0,
    "S58C3a_rp_r_paid_apps": 0,
    "S58C3b_rp_r_paid_stud": 0,
    "S58C4a_rp_n_paid_apps": 4,
    "S58C4b_rp_n_paid_stud": 8,
    "VC1_for_cause": 0
  }
]
```
#### Sample JSON POST body with invalid data (the response will have errors)
```json
[
  {
    "state_id": "VA",
    "type_sfa_private": 0,
    "school_year_from": 2017,
    "school_year_to": 2018,
    "S11A_non_rcci_schl": 30,
    "S11B_non_rcci_stud": 5,
    "S12A_rcci_schl": 10,
    "S12B_rcci_stud": 3,
    "S12aA_rcci_day_schl": 12,
    "S12aB_rcci_day_stud": 4,
    "S12bA_rcci_non_day_schl": 12,
    "S12bB_rcci_non_day_stud": 5,
    "S21A_base_23_schl": 8,
    "S21B_base_23_stud": 1,
    "S22A_non_base_23_schl": 14,
    "S22B_non_base_23_stud": 1,
    "S22aB_non_base_23_free_stud": 1,
    "S22bB_non_base_23_rp_stud": 1,
    "S23A_cep_schl": 17,
    "S23B_cep_stud": 1,
    "S24A_alt_both_schl": 16,
    "S24B_alt_both_stud": 1,
    "S25A_alt_one_only_schl": 57,
    "S25B_alt_one_only_stud": 1,
    "S31_dc_not_required": 1,
    "S32B_dc_snap_stud": 26,
    "S33B_dc_other_stud": 73,
    "S34B_free_snap_letter_stud": 45,
    "S41A_free_doc_apps": 1,
    "S41B_free_doc_stud": 1,
    "S42A_free_inc_apps": 1,
    "S42B_free_inc_stud": 1,
    "S43A_rp_inc_apps": 7,
    "S43B_rp_inc_stud": 100,
    "T1_tot_free": 20,
    "T2_tot_rp": 1,
    "S51_exempt": 0,
    "S52_yes_by_verif": 1,
    "S52_yes_after_verif": 1,
    "S52_no_verif": 1,
    "S531_verif_type_standard": 1,
    "S532_verif_type_alt_1": 1,
    "S533_verif_type_alt_2": 1,
    "S54_error": 10,
    "S55_selected_apps": 10,
    "S56_no_verif_sfa": 10,
    "S57A_confirm_verf_apps": 144,
    "S57B_confirm_verf_stud": 144,
    "S58A1a_free_cat_r_nc_apps": 10,
    "S58A1b_free_cat_r_nc_stud": 10,
    "S58A2a_free_cat_r_rp_apps": 10,
    "S58A2b_free_cat_r_rp_stud": 10,
    "S58A3a_free_cat_r_paid_apps": 10,
    "S58A3b_free_cat_r_paid_stud": 10,
    "S58A4a_free_cat_n_paid_apps": 10,
    "S58A4b_free_cat_n_paid_stud": 10,
    "S58B1a_free_inc_r_nc_apps": 10,
    "S58B1b_free_inc_r_nc_stud": 10,
    "S58B2a_free_inc_r_rp_apps": 10,
    "S58B2b_free_inc_r_rp_stud": 10,
    "S58B3a_free_inc_r_paid_apps": 10,
    "S58B3b_free_inc_r_paid_stud": 10,
    "S58B4a_free_inc_n_paid_apps": 10,
    "S58B4b_free_inc_n_paid_stud": 10,
    "S58C1a_rp_r_nc_apps": 10,
    "S58C1b_rp_r_nc_stud": 10,
    "S58C2a_rp_r_free_apps": 10,
    "S58C2b_rp_r_free_stud": 10,
    "S58C3a_rp_r_paid_apps": 10,
    "S58C3b_rp_r_paid_stud": 10,
    "S58C4a_rp_n_paid_apps": 10,
    "S58C4b_rp_n_paid_stud": 10,
    "VC1_for_cause": 10
  }
]
```

### CSV
The data will have a header and a single row.  This can be saved in a file, and then pass to the endpoint for validation.  See [[REST API]] for details on how to do a POST request with this data.

#### Sample CSV POST body with valid data (the response will have no errors)
```csv
state_id,type_sfa_private,school_year_from,school_year_to,S11A_non_rcci_schl,S11B_non_rcci_stud,S12A_rcci_schl,S12B_rcci_stud,S12aA_rcci_day_schl,S12aB_rcci_day_stud,S12bA_rcci_non_day_schl,S12bB_rcci_non_day_stud,S21A_base_23_schl,S21B_base_23_stud,S22A_non_base_23_schl,S22B_non_base_23_stud,S22aB_non_base_23_free_stud,S22bB_non_base_23_rp_stud,S23A_cep_schl,S23B_cep_stud,S24A_alt_both_schl,S24B_alt_both_stud,S25A_alt_one_only_schl,S25B_alt_one_only_stud,S31_dc_not_required,S32B_dc_snap_stud,S33B_dc_other_stud,S34B_free_snap_letter_stud,S41A_free_doc_apps,S41B_free_doc_stud,S42A_free_inc_apps,S42B_free_inc_stud,S43A_rp_inc_apps,S43B_rp_inc_stud,T1_tot_free,T2_tot_rp,S51_exempt,S52_yes_by_verif,S52_yes_after_verif,S52_no_verif,S531_verif_type_standard,S532_verif_type_alt_1,S533_verif_type_alt_2,S54_error,S55_selected_apps,S56_no_verif_sfa,S57A_confirm_verf_apps,S57B_confirm_verf_stud,S58A1a_free_cat_r_nc_apps,S58A1b_free_cat_r_nc_stud,S58A2a_free_cat_r_rp_apps,S58A2b_free_cat_r_rp_stud,S58A3a_free_cat_r_paid_apps,S58A3b_free_cat_r_paid_stud,S58A4a_free_cat_n_paid_apps,S58A4b_free_cat_n_paid_stud,S58B1a_free_inc_r_nc_apps,S58B1b_free_inc_r_nc_stud,S58B2a_free_inc_r_rp_apps,S58B2b_free_inc_r_rp_stud,S58B3a_free_inc_r_paid_apps,S58B3b_free_inc_r_paid_stud,S58B4a_free_inc_n_paid_apps,S58B4b_free_inc_n_paid_stud,S58C1a_rp_r_nc_apps,S58C1b_rp_r_nc_stud,S58C2a_rp_r_free_apps,S58C2b_rp_r_free_stud,S58C3a_rp_r_paid_apps,S58C3b_rp_r_paid_stud,S58C4a_rp_n_paid_apps,S58C4b_rp_n_paid_stud,VC1_for_cause
CA,0,2016,2017,17,8747,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0 ,2320,200,0,39,49,406,685,290,505,3254,505,0,1,0,0,1,0,0,37,23,1,0,0,1,1,0,0,0,0,1,3,3,5,0,0,0,0,9,17,5,9,0,0,0,0,4,8,0
```

#### Sample CSV POST body with invalid data (the response will have errors)
```csv
state_id,type_sfa_private,school_year_from,school_year_to,S11A_non_rcci_schl,S11B_non_rcci_stud,S12A_rcci_schl,S12B_rcci_stud,S12aA_rcci_day_schl,S12aB_rcci_day_stud,S12bA_rcci_non_day_schl,S12bB_rcci_non_day_stud,S21A_base_23_schl,S21B_base_23_stud,S22A_non_base_23_schl,S22B_non_base_23_stud,S22aB_non_base_23_free_stud,S22bB_non_base_23_rp_stud,S23A_cep_schl,S23B_cep_stud,S24A_alt_both_schl,S24B_alt_both_stud,S25A_alt_one_only_schl,S25B_alt_one_only_stud,S31_dc_not_required,S32B_dc_snap_stud,S33B_dc_other_stud,S34B_free_snap_letter_stud,S41A_free_doc_apps,S41B_free_doc_stud,S42A_free_inc_apps,S42B_free_inc_stud,S43A_rp_inc_apps,S43B_rp_inc_stud,T1_tot_free,T2_tot_rp,S51_exempt,S52_yes_by_verif,S52_yes_after_verif,S52_no_verif,S531_verif_type_standard,S532_verif_type_alt_1,S533_verif_type_alt_2,S54_error,S55_selected_apps,S56_no_verif_sfa,S57A_confirm_verf_apps,S57B_confirm_verf_stud,S58A1a_free_cat_r_nc_apps,S58A1b_free_cat_r_nc_stud,S58A2a_free_cat_r_rp_apps,S58A2b_free_cat_r_rp_stud,S58A3a_free_cat_r_paid_apps,S58A3b_free_cat_r_paid_stud,S58A4a_free_cat_n_paid_apps,S58A4b_free_cat_n_paid_stud,S58B1a_free_inc_r_nc_apps,S58B1b_free_inc_r_nc_stud,S58B2a_free_inc_r_rp_apps,S58B2b_free_inc_r_rp_stud,S58B3a_free_inc_r_paid_apps,S58B3b_free_inc_r_paid_stud,S58B4a_free_inc_n_paid_apps,S58B4b_free_inc_n_paid_stud,S58C1a_rp_r_nc_apps,S58C1b_rp_r_nc_stud,S58C2a_rp_r_free_apps,S58C2b_rp_r_free_stud,S58C3a_rp_r_paid_apps,S58C3b_rp_r_paid_stud,S58C4a_rp_n_paid_apps,S58C4b_rp_n_paid_stud,VC1_for_cause
VA,0,2017,2018,30,5,10,3,12,4,12,5,8,1,14,1,1,1,17,1,16,1,57,1,1,26,73,45,1,1,1,1,7,100,20,1,0,1,1,1,1,1,1,10,10,10,144,144,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10
```

See [[REST API]] to understand how to put together a HTTP POST request.  And see [[Validation Output]] to understand the response using these inputs.