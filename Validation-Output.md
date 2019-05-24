**(Need to update sample data to make it more FNS specific)**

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
    - **row_number** - a number to indicate the row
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
                "category",
                "dollars_budgeted",
                "dollars_spent",
                "extra"
            ],
            "whole_table_errors": [
                {
                    "severity": "Error",
                    "code": "extra-header",
                    "message": "There is an extra header in column 4",
                    "error_columns": []
                }
            ],
            "rows": [
                {
                    "row_number": 2,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": "blank-row",
                            "message": "Row 2 is completely blank",
                            "error_columns": []
                        }
                    ],
                    "data": {
                        "category": "",
                        "dollars_budgeted": "",
                        "dollars_spent": "",
                        "extra": ""
                    }
                },
                {
                    "row_number": 3,
                    "errors": [],
                    "data": {
                        "category": "pencils",
                        "dollars_budgeted": "500",
                        "dollars_spent": "400",
                        "extra": "1"
                    }
                },
                {
                    "row_number": 4,
                    "errors": [
                        {
                            "severity": "Error",
                            "code": null,
                            "message": "spending should not exceed budget",
                            "error_columns": [
                                "dollars_budgeted",
                                "dollars_spent"
                            ]
                        }
                    ],
                    "data": {
                        "category": "red tape",
                        "dollars_budgeted": "2000",
                        "dollars_spent": "2300",
                        "extra": "2"
                    }
                }
            ],
            "valid_row_count": 1,
            "invalid_row_count": 2
        }
    ],
    "valid": false
}
```

##### Error Codes

There are different types of error codes being used here.  There are error codes provided by [GoodTables Validator](#GoodTables-Validator), and FNS Edit Checks.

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