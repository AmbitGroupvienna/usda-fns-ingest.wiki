These are the headers (CSV format) and keys (JSON format) being used in the API input file.  Consider the column "New Name Used" here as the latest you should use.

The old field names have some extra data such as `_16_` prefix and inconsistency with capitalization.  Here's a new name used in the API.  There are a few fields that will no longer be required because the purpose of the tool is to help validate the data before submission, and not to identify a particular school.  These fields are strike-out here.

| Fields in FNS-742 | Name used in old USDA Data Ingestor (No longer being used now) | New Name Used |
|-------------------|-----------------------------------|------------------|
| State Agency Name | _16_State_ID | state_id |
| ~~SFA ID #~~ | ~~_16_SFA_ID~~ | ~~sfa_id~~ |
| ~~Type of SFA: Public~~ | ~~_16_TypeSFA_Public~~ | ~~type_sfa_public~~ |
| Type of SFA: Private | _16_TypeSFA_Private | type_sfa_private |
| School Year From | _16_School_Year_From | school_year_from |
| School Year To | _16_School_Year_To | school_year_to |
| ~~SFA Name~~ | ~~_16_SFA_Name~~ | ~~sfa_name~~ |
| ~~SFA City~~ | ~~_16_SFA_City~~ | ~~sfa_city~~ |
| ~~SFA Zip Code~~ | ~~_16_SFA_Zip_Code~~ | ~~sfa_zip_code~~ |
| 1-1A | _16_11A_nonrcci_schl | S11A_non_rcci_schl |
| 1-1B | _16_11B_nonrcci_stud | S11B_non_rcci_stud |
| 1-2A | _16_12A_rcci_schl | S12A_rcci_schl |
| 1-2B | _16_12B_rcci_stud | S12B_rcci_stud |
| 1-2aA | _16_12aA_rcci_day_schl | S12aA_rcci_day_schl |
| 1-2aB | _16_12aB_rcci_day_stud | S12aB_rcci_day_stud |
| 1-2bA | _16_12bA_rcci_nonday_schl | S12bA_rcci_non_day_schl |
| 1-2bB | _16_12bB_rcci_nonday_stud | S12bB_rcci_non_day_stud |
| 2-1A | _16_21A_base23_schl | S21A_base_23_schl |
| 2-1B | _16_21B_base23_stud | S21B_base_23_stud |
| 2-2A | _16_22A_nonbase23_schl | S22A_non_base_23_schl |
| 2-2B | _16_22B_nonbase23_stud | S22B_non_base_23_stud |
| 2-2aB | _16_22aB_nonbase23_free_stud | S22aB_non_base_23_free_stud |
| 2-2bB | _16_22bB_nonbase23_rp_stud | S22bB_non_base_23_rp_stud |
| 2-3A | _16_23A_cep_schl | S23A_cep_schl |
| 2-3B | _16_23B_cep_stud | S23B_cep_stud |
| 2-4A | _16_24A_altboth_schl | S24A_alt_both_schl |
| 2-4B | _16_24B_altboth_stud | S24B_alt_both_stud |
| 2-5A | _16_25A_altoneonly_schl | S25A_alt_one_only_schl |
| 2-5B | _16_25B_altoneonly_stud | S25B_alt_one_only_stud |
| 3-1 | _16_31_dc_notrequired | S31_dc_not_required |
| 3-2B | _16_32B_dc_snap_stud | S32B_dc_snap_stud |
| 3-3B | _16_33B_dc_other_stud | S33B_dc_other_stud |
| 3-4B | _16_34B_free_snapletter_stud | S34B_free_snap_letter_stud |
| 4-1A | _16_41A_free_doc_apps | S41A_free_doc_apps |
| 4-1B | _16_41B_free_doc_stud | S41B_free_doc_stud |
| 4-2A | _16_42A_free_inc_apps | S42A_free_inc_apps |
| 4-2B | _16_42B_free_inc_stud | S42B_free_inc_stud |
| 4-3A | _16_43A_rp_inc_apps | S43A_rp_inc_apps |
| 4-3B | _16_43B_rp_inc_stud | S43B_rp_inc_stud |
| T-1 | _16_t1_tot_free | T1_tot_free |
| T-2 | _16_t2_tot_rp | T2_tot_rp |
| 5-1 | _16_51_exempt | S51_exempt |
| 5-2-yes-by | _16_52_verif_yes_before | S52_yes_by_verif |
| 5-2-yes-after | _16_52_verif_yes_after | S52_yes_after_verif |
| 5-2-no | _16_52_verif_no | S52_no_verif |
| 5-3-1 | _16_53_verif_type_standard | S531_verif_type_standard |
| 5-3-2 | _16_53_verif_type_alt1 | S532_verif_type_alt_1 |
| 5-3-3 | _16_53_verif_type_alt2 | S533_verif_type_alt_2 |
| 5-4 | _16_54_error | S54_error |
| 5-5 | _16_55_selected_apps | S55_selected_apps |
| 5-6 | _16_56_noverif_sfa | S56_no_verif_sfa |
| 5-7A | _16_57A_confirmverf_apps | S57A_confirm_verf_apps |
| 5-7B | _16_57B_confirmverf_stud | S57B_confirm_verf_stud |
| 5-8-A1a | _16_58AA_freecat1_r_nc_apps | S58A1a_free_cat_r_nc_apps |
| 5-8-A1b | _16_58AB_freecat1_r_nc_stud | S58A1b_free_cat_r_nc_stud |
| 5-8-A2a | _16_58AA_freecat2_r_rp_apps | S58A2a_free_cat_r_rp_apps |
| 5-8-A2b | _16_58AB_freecat2_r_rp_stud | S58A2b_free_cat_r_rp_stud |
| 5-8-A3a | _16_58AA_freecat3_r_paid_apps | S58A3a_free_cat_r_paid_apps |
| 5-8-A3b | _16_58AB_freecat3_r_paid_stud | S58A3b_free_cat_r_paid_stud |
| 5-8-A4a | _16_58AA_freecat4_n_paid_apps | S58A4a_free_cat_n_paid_apps |
| 5-8-A4b | _16_58AB_freecat4_n_paid_stud | S58A4b_free_cat_n_paid_stud |
| 5-8-B1a | _16_58BA_freeinc1_r_nc_apps | S58B1a_free_inc_r_nc_apps |
| 5-8-B1b | _16_58BB_freeinc1_r_nc_stud | S58B1b_free_inc_r_nc_stud |
| 5-8-B2a | _16_58BA_freeinc2_r_rp_apps | S58B2a_free_inc_r_rp_apps |
| 5-8-B2b | _16_58BB_freeinc2_r_rp_stud | S58B2b_free_inc_r_rp_stud |
| 5-8-B3a | _16_58BA_freeinc3_r_paid_apps | S58B3a_free_inc_r_paid_apps |
| 5-8-B3b | _16_58BB_freeinc3_r_paid_stud | S58B3b_free_inc_r_paid_stud |
| 5-8-B4a | _16_58BA_freeinc4_n_paid_apps | S58B4a_free_inc_n_paid_apps |
| 5-8-B4b | _16_58BB_freeinc4_n_paid_stud | S58B4b_free_inc_n_paid_stud |
| 5-8-C1a | _16_58CA_rp1_r_nc_apps | S58C1a_rp_r_nc_apps |
| 5-8-C1b | _16_58CB_rp1_r_nc_stud | S58C1b_rp_r_nc_stud |
| 5-8-C2a | _16_58CA_rp2_r_free_apps | S58C2a_rp_r_free_apps |
| 5-8-C2b | _16_58CB_rp2_r_free_stud | S58C2b_rp_r_free_stud |
| 5-8-C3a | _16_58CA_rp3_r_paid_apps | S58C3a_rp_r_paid_apps |
| 5-8-C3b | _16_58CB_rp3_r_paid_stud | S58C3b_rp_r_paid_stud |
| 5-8-C4a | _16_58CA_rp4_n_paid_apps | S58C4a_rp_n_paid_apps |
| 5-8-C4b | _16_58CB_rp4_n_paid_stud | S58C4b_rp_n_paid_stud |
| VC-1 | _16_vc1_forcause | VC1_for_cause |