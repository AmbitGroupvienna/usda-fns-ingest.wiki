These are the headers (CSV format) and keys (JSON format) being used in the API input file.  Consider the column "New Name Used" here as the latest you should use.

Here are the field names used in the API.  There are a few fields that will no longer be required because the purpose of the tool is to help validate the data before submission, and not to identify a particular school.  These fields are strike-out here.  So please **DO NOT** include these fields in your data.

| Fields in FNS-742 | New Name Used |
|-------------------|------------------|
| State Agency Name | state_id |
| ~~SFA ID #~~ | ~~sfa_id~~ |
| ~~Type of SFA: Public~~ | ~~type_sfa_public~~ |
| Type of SFA: Private | type_sfa_private |
| School Year From | school_year_from |
| School Year To | school_year_to |
| ~~SFA Name~~ | ~~sfa_name~~ |
| ~~SFA City~~ | ~~sfa_city~~ |
| ~~SFA Zip Code~~ | ~~sfa_zip_code~~ |
| 1-1A | S11A_non_rcci_schl |
| 1-1B | S11B_non_rcci_stud |
| 1-2A | S12A_rcci_schl |
| 1-2B | S12B_rcci_stud |
| 1-2aA | S12aA_rcci_day_schl |
| 1-2aB | S12aB_rcci_day_stud |
| 1-2bA | S12bA_rcci_non_day_schl |
| 1-2bB | S12bB_rcci_non_day_stud |
| 2-1A | S21A_base_23_schl |
| 2-1B | S21B_base_23_stud |
| 2-2A | S22A_non_base_23_schl |
| 2-2B | S22B_non_base_23_stud |
| 2-2aB | S22aB_non_base_23_free_stud |
| 2-2bB | S22bB_non_base_23_rp_stud |
| 2-3A | S23A_cep_schl |
| 2-3B | S23B_cep_stud |
| 2-4A | S24A_alt_both_schl |
| 2-4B | S24B_alt_both_stud |
| 2-5A | S25A_alt_one_only_schl |
| 2-5B | S25B_alt_one_only_stud |
| 3-1 | S31_dc_not_required |
| 3-2B | S32B_dc_snap_stud |
| 3-3B | S33B_dc_other_stud |
| 3-4B | S34B_free_snap_letter_stud |
| 4-1A | S41A_free_doc_apps |
| 4-1B | S41B_free_doc_stud |
| 4-2A | S42A_free_inc_apps |
| 4-2B | S42B_free_inc_stud |
| 4-3A | S43A_rp_inc_apps |
| 4-3B | S43B_rp_inc_stud |
| T-1 | T1_tot_free |
| T-2 | T2_tot_rp |
| 5-1 | S51_exempt |
| 5-2-yes-by | S52_yes_by_verif |
| 5-2-yes-after | S52_yes_after_verif |
| 5-2-no | S52_no_verif |
| 5-3-1 | S531_verif_type_standard |
| 5-3-2 | S532_verif_type_alt_1 |
| 5-3-3 | S533_verif_type_alt_2 |
| 5-4 | S54_error |
| 5-5 | S55_selected_apps |
| 5-6 | S56_no_verif_sfa |
| 5-7A | S57A_confirm_verf_apps |
| 5-7B | S57B_confirm_verf_stud |
| 5-8-A1a | S58A1a_free_cat_r_nc_apps |
| 5-8-A1b | S58A1b_free_cat_r_nc_stud |
| 5-8-A2a | S58A2a_free_cat_r_rp_apps |
| 5-8-A2b | S58A2b_free_cat_r_rp_stud |
| 5-8-A3a | S58A3a_free_cat_r_paid_apps |
| 5-8-A3b | S58A3b_free_cat_r_paid_stud |
| 5-8-A4a | S58A4a_free_cat_n_paid_apps |
| 5-8-A4b | S58A4b_free_cat_n_paid_stud |
| 5-8-B1a | S58B1a_free_inc_r_nc_apps |
| 5-8-B1b | S58B1b_free_inc_r_nc_stud |
| 5-8-B2a | S58B2a_free_inc_r_rp_apps |
| 5-8-B2b | S58B2b_free_inc_r_rp_stud |
| 5-8-B3a | S58B3a_free_inc_r_paid_apps |
| 5-8-B3b | S58B3b_free_inc_r_paid_stud |
| 5-8-B4a | S58B4a_free_inc_n_paid_apps |
| 5-8-B4b | S58B4b_free_inc_n_paid_stud |
| 5-8-C1a | S58C1a_rp_r_nc_apps |
| 5-8-C1b | S58C1b_rp_r_nc_stud |
| 5-8-C2a | S58C2a_rp_r_free_apps |
| 5-8-C2b | S58C2b_rp_r_free_stud |
| 5-8-C3a | S58C3a_rp_r_paid_apps |
| 5-8-C3b | S58C3b_rp_r_paid_stud |
| 5-8-C4a | S58C4a_rp_n_paid_apps |
| 5-8-C4b | S58C4b_rp_n_paid_stud |
| VC-1 | VC1_for_cause |