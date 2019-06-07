### Responses

After data is posted to the `validate` endpoint, one will expect a JSON response.

#### HTTP Code: 200 - OK

##### Description

The response will be a JSON object with the following items:
  - **tables** - a list of **table** JSON objects
  - **valid** - boolean to indicates whether the data is valid or not

##### Definitions
  - **table** - a JSON object with the following items:
    - **headers** - a list of field names for the data
    - **whole_table_errors** - a list of **error** JSON objects that are related to the entire table
    - **rows** - a list of **row** JSON objects
    - **valid_row_count** - an integer indicates the number of valid rows in the data
    - **invalid_row_count** - an integer indicates the number of invalid rows in the data


  - **row** -  a JSON object that indicates the errors each row has:
    - **row_number** - a number to indicate the row.  row_number starts at 2 if there's error in that row because row 1 is the header row, and row 2 is the first data row.
    - **errors** - a list of **error** JSON objects for this row
    - **data** - a dictionary of key (field name) / value (data for that field) pairs


  - **error** - a JSON object that indicates the details of an error
    - **severity** - severity of this error, right now `Error` or `Warning`
    - **code** - error code.  See [Error Codes](#error-codes) for details
    - **message** - error message that describe what the error is
    - **error_columns** - a list of all the field names that are associated with this error

##### Example Value

```json
{
    "tables": [
        {
            "headers": [
                "state_id",
                "type_sfa_private",
                "school_year_from",
                "school_year_to",
                "S11A_non_rcci_schl",
                "S11B_non_rcci_stud",
                "S12A_rcci_schl",
                "S12B_rcci_stud",
                "S12aA_rcci_day_schl",
                "S12aB_rcci_day_stud",
                "S12bA_rcci_non_day_schl",
                "S12bB_rcci_non_day_stud",
                "S21A_base_23_schl",
                "S21B_base_23_stud",
                "S22A_non_base_23_schl",
                "S22B_non_base_23_stud",
                "S22aB_non_base_23_free_stud",
                "S22bB_non_base_23_rp_stud",
                "S23A_cep_schl",
                "S23B_cep_stud",
                "S24A_alt_both_schl",
                "S24B_alt_both_stud",
                "S25A_alt_one_only_schl",
                "S25B_alt_one_only_stud",
                "S31_dc_not_required",
                "S32B_dc_snap_stud",
                "S33B_dc_other_stud",
                "S34B_free_snap_letter_stud",
                "S41A_free_doc_apps",
                "S41B_free_doc_stud",
                "S42A_free_inc_apps",
                "S42B_free_inc_stud",
                "S43A_rp_inc_apps",
                "S43B_rp_inc_stud",
                "T1_tot_free",
                "T2_tot_rp",
                "S51_exempt",
                "S52_yes_by_verif",
                "S52_yes_after_verif",
                "S52_no_verif",
                "S531_verif_type_standard",
                "S532_verif_type_alt_1",
                "S533_verif_type_alt_2",
                "S54_error",
                "S55_selected_apps",
                "S56_no_verif_sfa",
                "S57A_confirm_verf_apps",
                "S57B_confirm_verf_stud",
                "S58A1a_free_cat_r_nc_apps",
                "S58A1b_free_cat_r_nc_stud",
                "S58A2a_free_cat_r_rp_apps",
                "S58A2b_free_cat_r_rp_stud",
                "S58A3a_free_cat_r_paid_apps",
                "S58A3b_free_cat_r_paid_stud",
                "S58A4a_free_cat_n_paid_apps",
                "S58A4b_free_cat_n_paid_stud",
                "S58B1a_free_inc_r_nc_apps",
                "S58B1b_free_inc_r_nc_stud",
                "S58B2a_free_inc_r_rp_apps",
                "S58B2b_free_inc_r_rp_stud",
                "S58B3a_free_inc_r_paid_apps",
                "S58B3b_free_inc_r_paid_stud",
                "S58B4a_free_inc_n_paid_apps",
                "S58B4b_free_inc_n_paid_stud",
                "S58C1a_rp_r_nc_apps",
                "S58C1b_rp_r_nc_stud",
                "S58C2a_rp_r_free_apps",
                "S58C2b_rp_r_free_stud",
                "S58C3a_rp_r_paid_apps",
                "S58C3b_rp_r_paid_stud",
                "S58C4a_rp_n_paid_apps",
                "S58C4b_rp_n_paid_stud",
                "VC1_for_cause",
                "extra"
            ],
            "whole_table_errors": [
                {
                    "severity": "Error",
                    "code": "extra-header",
                    "message": "There is an extra header in column 74 (extra)",
                    "error_columns": ["extra"]
                }
            ],
            "rows": [
                {
                    "row_number": 2,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "1",
                            "message": "Total schools (not including RCCIs) cannot be greater than total students in school. (In other words, there cannot be more schools than students.) Please correct the numbers in fields 1-1:A and/or 1-1:B.",
                            "error_columns": [
                                "S11A_non_rcci_schl",
                                "S11B_non_rcci_stud"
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
                        ...
                        {
                            "severity": "Warning",
                            "code": "124W",
                            "message": "The number of applications reported as being verified for cause is greater than the total number of approved applications. (For this to be correct, applications must have been selected for verification for cause after October 1st.)  Please confirm the numbers in Section 4 and/or VC-1.",
                            "error_columns": [
                                "S41A_free_doc_apps",
                                "S42A_free_inc_apps",
                                "S43A_rp_inc_apps",
                                "VC1_for_cause"
                            ]
                        }
                    ],
                    "data": {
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
                        "VC1_for_cause": 10,
                        "extra": 1
                    }
                }
            ],
            "valid_row_count": 0,
            "invalid_row_count": 1
        }
    ],
    "valid": false
}
```

##### Error Codes

There are different types of error codes being used here.  There are error codes provided by [GoodTables Validator](#GoodTables-Validator), and [FNS Edit Checks](#FNS-Edit-Checks).

###### GoodTables Validator

GoodTables validator comes with its own set of error codes.  See the [validation](https://github.com/frictionlessdata/goodtables-py#validation) it performs where each check is an error code. Here's the [data quality specification](https://github.com/frictionlessdata/data-quality-spec/blob/master/spec.json) that defines all the available error codes from GoodTables.

###### FNS Edit Checks

FNS has edit checks that have their own set of error code.  See the latest [rules specification](https://github.com/18F/usda-fns-ingest/blob/master/usda_fns_ingestor/usda_sql_rules.yml) for details.  Each edit checks have an `error_code` and their own specific messages.  If the data failed an edit checks, the error code and message will be shown in the validation output (response).  If a particular field that requires to run the check is missing, the error message will be different than what is specified in the rules specification.

#### HTTP Code: 400 - Bad Request

##### Description

The response will be a JSON object to indicate the error.


##### Example Value

i.e. This is to indicate incorrect JSON format when media type is JSON.

```json
{
    "detail": "JSON parse error - Expecting value: line 1 column 1 (char 0)"
}
```