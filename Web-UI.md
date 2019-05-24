**(May pull out input/output to its own section, since Web UI and API will have the same input and output)**

**(Update sample data as they are outdated)**

The FNS Data Validation Service includes a simple web UI that allows a user to interactively upload files and see validation results. You can access the web UI on the instance where the validator is running at `https://{host-name}/data_ingest/api/validate/`.

## Input

Data can be submitted in either JSON or CSV format. Data needs to have keys (for JSON), column names (for CSV that match the following names on the second column from [this field mappings listing](FNS-742-Field-Mappings).

### JSON format

If using JSON, the validation service expects a list of objects (dictionaries) with the fields as specified in the field mappings document.

```json
[
    {
        "state_id": "VA",
        "sfa_id": "123",
        "type_sfa_public": "1",
        "type_sfa_private": 0,
        "school_year_from": 2017,
        …
    },
    {
        "state_id": "PA",
        "sfa_id": "124",
        "type_sfa_public": "1",
        "type_sfa_private": 0,
        "school_year_from": 2017,
        …
    },
    …
]

```

Start with one set of data first (this is an array with one object/dictionary). You can see a [sample input in JSON format](#sample-input-json) below.

* Go to `https://{host-name}/data_ingest/api/validate/`
* For “Media type:” Choose: `application/json`
* For “Content:” Paste in the JSON
* Click “Post”

### CSV format
If using CSV, a header row is expected before the data.  You can see a [sample input in CSV format] below (#sample-input-csv).

* Go to `https://{host-name}/data_ingest/api/validate/`
* For “Media type:” Choose: text/csv
* For “Content:” Paste in CSV
* Click “Post”

## Output

You can view the [validation output specification](Validation-Output).

You can see [Sample Output for this particular input](#sample-output) below.


### Sample Input (JSON)

```json
[
    {
        "state_id": "VA",
        "sfa_id": "123",
        "type_sfa_public": "1",
        "type_sfa_private": 0,
        "school_year_from": 2017,
        "school_year_to": 2018,
        "sfa_name": "test 1",
        "sfa_city": "Alex",
        "sfa_zip_code": 22302,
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

### Sample Input (CSV)

```csv
state_id,sfa_id,type_sfa_public,type_sfa_private,school_year_from,school_year_to,sfa_name,sfa_city,sfa_zip_code,S11A_non_rcci_schl,S11B_non_rcci_stud,S12A_rcci_schl,S12B_rcci_stud,S12aA_rcci_day_schl,S12aB_rcci_day_stud,S12bA_rcci_non_day_schl,S12bB_rcci_non_day_stud,S21A_base_23_schl,S21B_base_23_stud,S22A_non_base_23_schl,S22B_non_base_23_stud,S22aB_non_base_23_free_stud,S22bB_non_base_23_rp_stud,S23A_cep_schl,S23B_cep_stud,S24A_alt_both_schl,S24B_alt_both_stud,S25A_alt_one_only_schl,S25B_alt_one_only_stud,S31_dc_not_required,S32B_dc_snap_stud,S33B_dc_other_stud,S34B_free_snap_letter_stud,S41A_free_doc_apps,S41B_free_doc_stud,S42A_free_inc_apps,S42B_free_inc_stud,S43A_rp_inc_apps,S43B_rp_inc_stud,T1_tot_free,T2_tot_rp,S51_exempt,S52_yes_by_verif,S52_yes_after_verif,S52_no_verif,S531_verif_type_standard,S532_verif_type_alt_1,S533_verif_type_alt_2,S54_error,S55_selected_apps,S56_no_verif_sfa,S57A_confirm_verf_apps,S57B_confirm_verf_stud,S58A1a_free_cat_r_nc_apps,S58A1b_free_cat_r_nc_stud,S58A2a_free_cat_r_rp_apps,S58A2b_free_cat_r_rp_stud,S58A3a_free_cat_r_paid_apps,S58A3b_free_cat_r_paid_stud,S58A4a_free_cat_n_paid_apps,S58A4b_free_cat_n_paid_stud,S58B1a_free_inc_r_nc_apps,S58B1b_free_inc_r_nc_stud,S58B2a_free_inc_r_rp_apps,S58B2b_free_inc_r_rp_stud,S58B3a_free_inc_r_paid_apps,S58B3b_free_inc_r_paid_stud,S58B4a_free_inc_n_paid_apps,S58B4b_free_inc_n_paid_stud,S58C1a_rp_r_nc_apps,S58C1b_rp_r_nc_stud,S58C2a_rp_r_free_apps,S58C2b_rp_r_free_stud,S58C3a_rp_r_paid_apps,S58C3b_rp_r_paid_stud,S58C4a_rp_n_paid_apps,S58C4b_rp_n_paid_stud,VC1_for_cause
VA,123,1,0,2017,2018,test 1,Alex,22302,30,5,10,3,12,4,12,5,8,1,14,1,1,1,17,1,16,1,57,1,1,26,73,45,1,1,1,1,7,100,20,1,0,1,1,1,1,1,1,10,10,10,144,144,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10,10
```

### Sample Output

```http
HTTP 200 OK
Allow: OPTIONS, POST
Content-Type: application/json
Vary: Accept
```

```json
{
	"tables": [{
		"invalid_row_count": 1,
		"valid_row_count": 0,
		"whole_table_errors": [],
		"headers": [
			"S12bB_rcci_non_day_stud",
			"S12bA_rcci_non_day_schl",
			"S12aB_rcci_day_stud",
			"S532_verif_type_alt_1",
			"S58C4a_rp_n_paid_apps",
			"school_year_to",
			"S58B4b_free_inc_n_paid_stud",
			"S42B_free_inc_stud",
			"S58A3b_free_cat_r_paid_stud",
			"S31_dc_not_required",
			"S54_error",
			"S58A4a_free_cat_n_paid_apps",
			"S58A2a_free_cat_r_rp_apps",
			"S33B_dc_other_stud",
			"S52_no_verif",
			"S58C4b_rp_n_paid_stud",
			"VC1_for_cause",
			"S58C1a_rp_r_nc_apps",
			"S42A_free_inc_apps",
			"S22B_non_base_23_stud",
			"S12aA_rcci_day_schl",
			"S34B_free_snap_letter_stud",
			"S41B_free_doc_stud",
			"sfa_id",
			"S58A1a_free_cat_r_nc_apps",
			"S58A1b_free_cat_r_nc_stud",
			"S58C2a_rp_r_free_apps",
			"type_sfa_private",
			"S531_verif_type_standard",
			"S12A_rcci_schl",
			"S22aB_non_base_23_free_stud",
			"S24A_alt_both_schl",
			"S58A4b_free_cat_n_paid_stud",
			"S58C3b_rp_r_paid_stud",
			"S56_no_verif_sfa",
			"S58B1a_free_inc_r_nc_apps",
			"type_sfa_public",
			"S12B_rcci_stud",
			"S52_yes_by_verif",
			"S32B_dc_snap_stud",
			"S41A_free_doc_apps",
			"S58B2a_free_inc_r_rp_apps",
			"S24B_alt_both_stud",
			"S22A_non_base_23_schl",
			"S43A_rp_inc_apps",
			"S21A_base_23_schl",
			"T1_tot_free",
			"S58B3a_free_inc_r_paid_apps",
			"S22bB_non_base_23_rp_stud",
			"S11B_non_rcci_stud",
			"S52_yes_after_verif",
			"S58C1b_rp_r_nc_stud",
			"S58B4a_free_inc_n_paid_apps",
			"S58B3b_free_inc_r_paid_stud",
			"S25A_alt_one_only_schl",
			"S57A_confirm_verf_apps",
			"school_year_from",
			"S58C2b_rp_r_free_stud",
			"S57B_confirm_verf_stud",
			"S11A_non_rcci_schl",
			"sfa_city",
			"S23A_cep_schl",
			"S58C3a_rp_r_paid_apps",
			"state_id",
			"S43B_rp_inc_stud",
			"S21B_base_23_stud",
			"S533_verif_type_alt_2",
			"S58B1b_free_inc_r_nc_stud",
			"S58A2b_free_cat_r_rp_stud",
			"T2_tot_rp",
			"sfa_name",
			"S23B_cep_stud",
			"sfa_zip_code",
			"S25B_alt_one_only_stud",
			"S51_exempt",
			"S55_selected_apps",
			"S58B2b_free_inc_r_rp_stud",
			"S58A3a_free_cat_r_paid_apps"
		],
		"rows": [{
			"row_number": 2,
			"data": {
				"S12bB_rcci_non_day_stud": 5,
				"S12bA_rcci_non_day_schl": 12,
				"S12aB_rcci_day_stud": 4,
				"S532_verif_type_alt_1": 1,
				"S58C4a_rp_n_paid_apps": 10,
				"school_year_to": 2018,
				"S58B4b_free_inc_n_paid_stud": 10,
				"S42B_free_inc_stud": 1,
				"S58A3b_free_cat_r_paid_stud": 10,
				"S31_dc_not_required": 1,
				"S54_error": 10,
				"S58A4a_free_cat_n_paid_apps": 10,
				"S58A2a_free_cat_r_rp_apps": 10,
				"S33B_dc_other_stud": 73,
				"S52_no_verif": 1,
				"S58C4b_rp_n_paid_stud": 10,
				"VC1_for_cause": 10,
				"S58C1a_rp_r_nc_apps": 10,
				"S42A_free_inc_apps": 1,
				"S22B_non_base_23_stud": 1,
				"S12aA_rcci_day_schl": 12,
				"S34B_free_snap_letter_stud": 45,
				"S41B_free_doc_stud": 1,
				"sfa_id": "123",
				"S58A1a_free_cat_r_nc_apps": 10,
				"S58A1b_free_cat_r_nc_stud": 10,
				"S58C2a_rp_r_free_apps": 10,
				"type_sfa_private": 0,
				"S531_verif_type_standard": 1,
				"S12A_rcci_schl": 10,
				"S22aB_non_base_23_free_stud": 1,
				"S24A_alt_both_schl": 16,
				"S58A4b_free_cat_n_paid_stud": 10,
				"S58C3b_rp_r_paid_stud": 10,
				"S56_no_verif_sfa": 10,
				"S58B1a_free_inc_r_nc_apps": 10,
				"type_sfa_public": "1",
				"S12B_rcci_stud": 3,
				"S52_yes_by_verif": 1,
				"S32B_dc_snap_stud": 26,
				"S41A_free_doc_apps": 1,
				"S58B2a_free_inc_r_rp_apps": 10,
				"S24B_alt_both_stud": 1,
				"S22A_non_base_23_schl": 14,
				"S43A_rp_inc_apps": 7,
				"S21A_base_23_schl": 8,
				"T1_tot_free": 20,
				"S58B3a_free_inc_r_paid_apps": 10,
				"S22bB_non_base_23_rp_stud": 1,
				"S11B_non_rcci_stud": 5,
				"S52_yes_after_verif": 1,
				"S58C1b_rp_r_nc_stud": 10,
				"S58B4a_free_inc_n_paid_apps": 10,
				"S58B3b_free_inc_r_paid_stud": 10,
				"S25A_alt_one_only_schl": 57,
				"S57A_confirm_verf_apps": 144,
				"school_year_from": 2017,
				"S58C2b_rp_r_free_stud": 10,
				"S57B_confirm_verf_stud": 144,
				"S11A_non_rcci_schl": 30,
				"sfa_city": "Alex",
				"S23A_cep_schl": 17,
				"S58C3a_rp_r_paid_apps": 10,
				"state_id": "VA",
				"S43B_rp_inc_stud": 100,
				"S21B_base_23_stud": 1,
				"S533_verif_type_alt_2": 1,
				"S58B1b_free_inc_r_nc_stud": 10,
				"S58A2b_free_cat_r_rp_stud": 10,
				"T2_tot_rp": 1,
				"sfa_name": "test 1",
				"S23B_cep_stud": 1,
				"sfa_zip_code": 22302,
				"S25B_alt_one_only_stud": 1,
				"S51_exempt": 0,
				"S55_selected_apps": 10,
				"S58B2b_free_inc_r_rp_stud": 10,
				"S58A3a_free_cat_r_paid_apps": 10
			},
			"errors": [{
					"severity": "Error",
					"code": "1",
					"message": "Total schools (not including RCCIs) cannot be greater than total students in school. (In other words, there cannot be more schools than students.) Please correct the numbers in fields 1-1:A and/or 1-1:B.",
					"error_columns": [
						"S11B_non_rcci_stud",
						"S11A_non_rcci_schl"
					]
				},
				{
					"severity": "Error",
					"code": "2",
					"message": "Total RCCIs cannot be greater than students in RCCIs. (In other words, there cannot be more RCCIs than students.) Please correct the numbers in fields 1-2:A and/or 1-2:B.",
					"error_columns": [
						"S12A_rcci_schl",
						"S12B_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "3",
					"message": "RCCIs with day students cannot be greater than total RCCIs. Please correct the numbers in fields 1-2:aA and/or 1-2:A.",
					"error_columns": [
						"S12aA_rcci_day_schl",
						"S12A_rcci_schl"
					]
				},
				{
					"severity": "Error",
					"code": "4",
					"message": "RCCIs with day students cannot be greater than total day students in RCCIs. (In other words, there cannot be more RCCIs than students.) Please correct the numbers in fields 1-2:aA and/or 1-2:aB.",
					"error_columns": [
						"S12aB_rcci_day_stud",
						"S12aA_rcci_day_schl"
					]
				},
				{
					"severity": "Error",
					"code": "5",
					"message": "Day students in RCCIs cannot be greater than total students in RCCIs. Please correct the numbers in fields 1-2:aB and/or 1-2:B.",
					"error_columns": [
						"S12aB_rcci_day_stud",
						"S12B_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "6",
					"message": "RCCIs with NO day students cannot be greater than total RCCIs. Please correct the numbers in fields 1-2:bA and/or 1-2:A.",
					"error_columns": [
						"S12bA_rcci_non_day_schl",
						"S12A_rcci_schl"
					]
				},
				{
					"severity": "Error",
					"code": "7",
					"message": "RCCIs with NO day students cannot be greater than the students in those RCCIs. (In other words, there cannot be more RCCIs than students.) Please correct the numbers in fields 1-2:bA and/or 1-2:bB.",
					"error_columns": [
						"S12bB_rcci_non_day_stud",
						"S12bA_rcci_non_day_schl"
					]
				},
				{
					"severity": "Error",
					"code": "8",
					"message": "Students in RCCIs with NO day students cannot be greater than total students in RCCIs. Please correct the numbers in fields 1-2:bB and/or 1-2:B.",
					"error_columns": [
						"S12bB_rcci_non_day_stud",
						"S12B_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "10",
					"message": "The number of RCCIs with day students and RCCIs with NO day students must equal the total number of RCCIs. Please correct the numbers in fields 1-2:aA, 1-2:bA and/or 1-2:A.",
					"error_columns": [
						"S12bA_rcci_non_day_schl",
						"S12aA_rcci_day_schl",
						"S12A_rcci_schl"
					]
				},
				{
					"severity": "Error",
					"code": "11",
					"message": "The number of students in RCCIs with day students and RCCIs with NO day students must be less than or equal to the total number of students in RCCIs. Please correct the numbers in fields 1-2:aB, 1-2:bB and/or 1-2:B.",
					"error_columns": [
						"S12bB_rcci_non_day_stud",
						"S12aB_rcci_day_stud",
						"S12B_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "17",
					"message": "The number of schools operating Provision 2/3 in a BASE year for NSLP and SBP cannot be greater than the number of students in those schools. Please correct the numbers in fields 2-1:A and/or 2-1:B.'",
					"error_columns": [
						"S21A_base_23_schl",
						"S21B_base_23_stud"
					]
				},
				{
					"severity": "Error",
					"code": "18",
					"message": "The number of schools operating Provision 2/3 in a NON-BASE year for NSLP and SBP cannot be greater than the number of students in those schools. Please correct the numbers in fields 2-2:A and/or 2-2:B.'",
					"error_columns": [
						"S22B_non_base_23_stud",
						"S22A_non_base_23_schl"
					]
				},
				{
					"severity": "Error",
					"code": "21",
					"message": "The number of schools operating the Community Eligibility Option (also known as the Community Eligibility Provision, or CEP) cannot be greater than the number of students in those schools. Please correct the numbers in fields 2-3:A and/or 2-3:B.'",
					"error_columns": [
						"S23A_cep_schl",
						"S23B_cep_stud"
					]
				},
				{
					"severity": "Error",
					"code": "22",
					"message": "The number of schools operating alternatives for NSLP and SBP cannot be greater than the number of students in those schools. Please correct the numbers in fields 2-4:A and/or 2-4:B.'",
					"error_columns": [
						"S24A_alt_both_schl",
						"S24B_alt_both_stud"
					]
				},
				{
					"severity": "Error",
					"code": "23",
					"message": "The number of schools operating an alternative provision for ONLY SBP or ONLY NSLP cannot be greater than the number of students in those schools. Please correct the numbers in fields 2-5:A and/or 2-5:B.'",
					"error_columns": [
						"S25A_alt_one_only_schl",
						"S25B_alt_one_only_stud"
					]
				},
				{
					"severity": "Error",
					"code": "24",
					"message": "The total number of FREE plus REDUCED PRICE students in schools operating Provision 2/3 in a NON-BASE year for NSLP and SBP cannot be greater than the total number of students in those schools. Please correct the numbers in fields 2-2a:B, 2-2b:B, and/or 2-2:B.'",
					"error_columns": [
						"S22B_non_base_23_stud",
						"S22aB_non_base_23_free_stud",
						"S22bB_non_base_23_rp_stud"
					]
				},
				{
					"severity": "Error",
					"code": "25",
					"message": "The number of schools operating special provisions cannot be greater than the total number of schools. (In other words, the number of schools in 2-1:A + 2-2:A + 2-3:A + 2-4:A + 2-5:A cannot be greater than the number of schools in 1-1:A + 1-2:A.) Please correct the numbers in Section1 and/or Section 2.'",
					"error_columns": [
						"S12A_rcci_schl",
						"S24A_alt_both_schl",
						"S22A_non_base_23_schl",
						"S21A_base_23_schl",
						"S25A_alt_one_only_schl",
						"S11A_non_rcci_schl",
						"S23A_cep_schl"
					]
				},
				{
					"severity": "Error",
					"code": "26",
					"message": "You have indicated that you were not required to perform direct certification with SNAP, but you are also reporting students who were directly certified with SNAP. Please correct your numbers in 3-1 and/or 3-2:B.'",
					"error_columns": [
						"S31_dc_not_required",
						"S32B_dc_snap_stud"
					]
				},
				{
					"severity": "Error",
					"code": "27",
					"message": "The number of students directly certified with SNAP cannot exceed the total number of students in the SFA. Please correct the numbers in fields 1-1:B, 1-2:B, and/or 3-2:B.'",
					"error_columns": [
						"S12B_rcci_stud",
						"S32B_dc_snap_stud",
						"S11B_non_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "28",
					"message": "The number of students directly certified with SNAP cannot exceed the total number of FREE students in the SFA. Please correct the numbers in fields 3-2:B and/or T-1.'",
					"error_columns": [
						"S32B_dc_snap_stud",
						"T1_tot_free"
					]
				},
				{
					"severity": "Error",
					"code": "29",
					"message": "The number of students directly certified through programs other than SNAP cannot exceed the total number of students in the SFA. Please correct the numbers in fields 1-1:B, 1-2:B, and/or 3-3:B.'",
					"error_columns": [
						"S33B_dc_other_stud",
						"S12B_rcci_stud",
						"S11B_non_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "30",
					"message": "The number of students directly certified through programs other than SNAP cannot exceed the total number of FREE students in the SFA. Please correct the numbers in fields 3-3:B and/or T-1.'",
					"error_columns": [
						"S33B_dc_other_stud",
						"T1_tot_free"
					]
				},
				{
					"severity": "Error",
					"code": "31",
					"message": "The number of students certified as FREE through the SNAP letter method cannot exceed the total number of students in the SFA. Please correct the numbers in fields 1-1:B + 1-2:B + and/or 3-4:B.'",
					"error_columns": [
						"S34B_free_snap_letter_stud",
						"S12B_rcci_stud",
						"S11B_non_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "32",
					"message": "The number of students certified as FREE through the SNAP letter method cannot exceed the total number of FREE students in the SFA. Please correct the numbers in fields 3-4:B and/or T-1.'",
					"error_columns": [
						"S34B_free_snap_letter_stud",
						"T1_tot_free"
					]
				},
				{
					"severity": "Error",
					"code": "38",
					"message": "The number of students in special provision schools, plus the number of students certified as FREE through direct certification and the SNAP letter method, plus the number of students approved by application cannot be greater than the total number of students in the SFA. Please correct the numbers so that 1-1:B + 1-2:B is greater than or equal to 2-2:B + 2-3:B + 2-4:B + 3-2:B + 3-3:B + 3-4:B + 4-1:B + 4-2:B + 4-3:B.",
					"error_columns": [
						"S42B_free_inc_stud",
						"S33B_dc_other_stud",
						"S22B_non_base_23_stud",
						"S34B_free_snap_letter_stud",
						"S41B_free_doc_stud",
						"S12B_rcci_stud",
						"S32B_dc_snap_stud",
						"S24B_alt_both_stud",
						"S11B_non_rcci_stud",
						"S43B_rp_inc_stud",
						"S23B_cep_stud"
					]
				},
				{
					"severity": "Error",
					"code": "39",
					"message": "Number of approved applications cannot be greater than the total number of students in the SFA. Please correct the numbers in Sections 1 and 4 so that 1-1:B + 1-2:B is greater than 4-1:A + 4-2:A + 4-3:A.",
					"error_columns": [
						"S42A_free_inc_apps",
						"S12B_rcci_stud",
						"S41A_free_doc_apps",
						"S43A_rp_inc_apps",
						"S11B_non_rcci_stud"
					]
				},
				{
					"severity": "Error",
					"code": "64",
					"message": "You are reporting on average [ x ] students per application for the reduced price applications. Even with the difference in reference dates for these two fields (Oct 1 vs Oct 31), this is unexpectedly high. Please correct the number of students and applications reported in fields 4-3:A and/or 4-3:B.",
					"error_columns": [
						"S43A_rp_inc_apps",
						"S43B_rp_inc_stud"
					]
				},
				{
					"severity": "Error",
					"code": "79",
					"message": "The total number of free students in T-1 must equal the number of students reported as free in non-base year provision schools (field 2-2a:B), plus the students approved as free through direct certification + including the SNAP letter method (all three fields in Section 3), plus the students approved as free on applications (fields 4-1:B and 4-2:B). Please correct the student fields in far right column in Sections 2, 3, and 4, and/or field T-1.",
					"error_columns": [
						"S42B_free_inc_stud",
						"S33B_dc_other_stud",
						"S34B_free_snap_letter_stud",
						"S41B_free_doc_stud",
						"S22aB_non_base_23_free_stud",
						"S32B_dc_snap_stud",
						"T1_tot_free"
					]
				},
				{
					"severity": "Error",
					"code": "80",
					"message": "The total number of reduced price students in T-2 must equal the number of students reported as reduced price in non-base year provision schools (field 2-2b:B), plus the students approved as reduced price on applications (field 4-3:B). Please correct the student fields in far right column in Sections 2 and 4, and/or field T-2.",
					"error_columns": [
						"S22bB_non_base_23_rp_stud",
						"S43B_rp_inc_stud",
						"T2_tot_rp"
					]
				},
				{
					"severity": "Error",
					"code": "81",
					"message": "Total free and reduced price students cannot be greater than the total number of students in the SFA. Please correct the numbers reported in fields 1-1:B, 1-2:B, T-1, and/or T-2.",
					"error_columns": [
						"S12B_rcci_stud",
						"T1_tot_free",
						"S11B_non_rcci_stud",
						"T2_tot_rp"
					]
				},
				{
					"severity": "Warning",
					"code": "83W",
					"message": "You have reported that you did not perform or complete verification in field 5-2, but you are also reporting results from verification. Please confirm your entry in field 5-2 and your results in 5-5, 5-7, 5-8, and VC-1.",
					"error_columns": [
						"S58C4a_rp_n_paid_apps",
						"S58A4a_free_cat_n_paid_apps",
						"S58A2a_free_cat_r_rp_apps",
						"S52_no_verif",
						"S58C1a_rp_r_nc_apps",
						"S42A_free_inc_apps",
						"S58A1a_free_cat_r_nc_apps",
						"S58C2a_rp_r_free_apps",
						"S58B1a_free_inc_r_nc_apps",
						"S41A_free_doc_apps",
						"S58B2a_free_inc_r_rp_apps",
						"S43A_rp_inc_apps",
						"S58B3a_free_inc_r_paid_apps",
						"S58B4a_free_inc_n_paid_apps",
						"S57A_confirm_verf_apps",
						"S58C3a_rp_r_paid_apps",
						"S51_exempt",
						"S58A3a_free_cat_r_paid_apps"
					]
				},
				{
					"severity": "Error",
					"code": "85",
					"message": "If you are NOT exempt from conducting verification you must answer when (or whether) you completed the verification process in field 5-2.",
					"error_columns": [
						"S52_no_verif",
						"S52_yes_by_verif",
						"S52_yes_after_verif",
						"S51_exempt"
					]
				},
				{
					"severity": "Error",
					"code": "86",
					"message": "If you are NOT exempt from conducting verification you must report what type of verification process you used in field 5-3.",
					"error_columns": [
						"S532_verif_type_alt_1",
						"S531_verif_type_standard",
						"S533_verif_type_alt_2",
						"S51_exempt"
					]
				},
				{
					"severity": "Error",
					"code": "88",
					"message": "Only one answer is allowed in field 5-2.",
					"error_columns": [
						"S52_no_verif",
						"S52_yes_by_verif",
						"S52_yes_after_verif"
					]
				},
				{
					"severity": "Error",
					"code": "89",
					"message": "Only one answer is allowed in field 5-3.",
					"error_columns": [
						"S532_verif_type_alt_1",
						"S531_verif_type_standard",
						"S533_verif_type_alt_2"
					]
				},
				{
					"severity": "Error",
					"code": "90",
					"message": "The number of applications selected for your verification sample in field 5-5 is greater than the total approved applications in Section 4. Please correct the numbers in fields 5-5 and/or Section 4.",
					"error_columns": [
						"S42A_free_inc_apps",
						"S41A_free_doc_apps",
						"S43A_rp_inc_apps",
						"S55_selected_apps"
					]
				},
				{
					"severity": "Warning",
					"code": "106W",
					"message": "You have indicated that you are conducting the 'alternate one' random sampling verification process and therefore you do not need to report the total number of error prone applications in field 5-4.",
					"error_columns": [
						"S532_verif_type_alt_1",
						"S54_error"
					]
				},
				{
					"severity": "Error",
					"code": "108",
					"message": "The number of error prone applications exceeds the total number of income applications in fields 4-2 and 4-3. Please correct the numbers reported in fields 4-2, 4-3, and/or 5-4.",
					"error_columns": [
						"S54_error",
						"S42A_free_inc_apps",
						"S43A_rp_inc_apps"
					]
				},
				{
					"severity": "Error",
					"code": "114",
					"message": "The number of applications reported in the results of verification in fields 5-7:A and the 5-8:As exceeds the total number of approved applications reported in fields 4-1, 4-2 and 4-3. Please correct the numbers in 5-7, the 5-8:As, and/or Section 4.",
					"error_columns": [
						"S58C4a_rp_n_paid_apps",
						"S58A4a_free_cat_n_paid_apps",
						"S58A2a_free_cat_r_rp_apps",
						"S58C1a_rp_r_nc_apps",
						"S42A_free_inc_apps",
						"S58A1a_free_cat_r_nc_apps",
						"S58C2a_rp_r_free_apps",
						"S58B1a_free_inc_r_nc_apps",
						"S41A_free_doc_apps",
						"S58B2a_free_inc_r_rp_apps",
						"S43A_rp_inc_apps",
						"S58B3a_free_inc_r_paid_apps",
						"S58B4a_free_inc_n_paid_apps",
						"S57A_confirm_verf_apps",
						"S58C3a_rp_r_paid_apps",
						"S58A3a_free_cat_r_paid_apps"
					]
				},
				{
					"severity": "Error",
					"code": "115",
					"message": "The number of applications verified by direct verification, reported in field 5-7:A is greater than the total number of approved applications. Please correct the numbers in 5-7 and/or Section 4.",
					"error_columns": [
						"S42A_free_inc_apps",
						"S41A_free_doc_apps",
						"S43A_rp_inc_apps",
						"S57A_confirm_verf_apps"
					]
				},
				{
					"severity": "Warning",
					"code": "120W",
					"message": "The number of students is equal to the number of applications for the direct verification fields (5-7:A and 5-7:B). Please confirm that the numbers reported in 5-7 fields are correct. Reminder: Be careful not to confuse direct verification with direct certification. Only applications that were selected in the verification sample and then confirmed as categorically eligible should be reported in 5-7.",
					"error_columns": [
						"S33B_dc_other_stud",
						"S34B_free_snap_letter_stud",
						"S32B_dc_snap_stud",
						"S57A_confirm_verf_apps",
						"S57B_confirm_verf_stud"
					]
				},
				{
					"severity": "Warning",
					"code": "124W",
					"message": "The number of applications reported as being verified for cause is greater than the total number of approved applications. (For this to be correct, applications must have been selected for verification for cause after October 1st.)  Please confirm the numbers in Section 4 and/or VC-1.",
					"error_columns": [
						"VC1_for_cause",
						"S42A_free_inc_apps",
						"S41A_free_doc_apps",
						"S43A_rp_inc_apps"
					]
				}
			]
		}]
	}],
	"valid": false,
	"valid_row_count": 0,
	"invalid_row_count": 1
}
```