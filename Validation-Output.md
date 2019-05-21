Validation Output (Alpha)
Validation is outputting in json format, here’s roughly what it is outputting using Open API Specification.

```yaml
  Error:
    type: "object"
    required:
    - "severity"
    - "code"
    - "message"
    - "error_columns"
    properties:
      severity:
        type: "string"
        enum:
        - "Error"
        - "Warning??"
      code:
        type: "integer"
      message:
        type: "string"
      error_columns:
        type: "array"
        items: "integer"

  Row:
    type: "object"
    required:
    - "row_number"
    - "data"
    - "errors"
    properties:
      row_number:
        type: "integer"
      data:
        type: "object"
        description: "Include all the column names and its corresponding data"
        ...
      errors:
        type: "array"
        items:
          $ref: "#/definition/Error"

  Table:
    type: "object"
    required:
    - "invalid_row_count"
    - "valid_row_count"
    - "whole_table_errors"
    - "headers"
    - "rows"
    properties:
      invalid_row_count:
        type: "integer"
      valid_row_count:
        type: "integer"
      whole_table_errors:
        type: "array"
        items:
          $ref: "#/definition/Error"
      headers:
        type: "array"
        items: "string"
      rows:
        type: "array"
        items: "#/definition/Row"

  Output:
    type: "object"
    required:
    - "tables"
    - "valid"
    - "valid_row_count"
    - "invalid_row_count"
    properties:
      tables:
        type: "array"
        items:
          $ref: "#/definitions/Table"
      valid:
        type: "boolean"
      valid_row_count:
        type: "integer"
      invalid_row_count:
        type: "integer"
```

A Sample output would look something like this (This doesn't have the actual data used by USDA, but JSON object keys look the same):

```json
{
    "valid": false,
    "tables": [
        {
            "valid_row_count": 2,
            "invalid_row_count": 3,
            "headers": [
                "Name",
                "Title",
                "level"
            ],
            "rows": [
                {
                    "row_number": 2,
                    "errors": [],
                    "data": {
                        "Name": "Guido",
                        "Title": "BDFL",
                        "level": "20"
                    }
                },
                {
                    "row_number": 3,
                    "errors": [
                        {
                            "code": "blank-row",
                            "message": "Row 3 is completely blank",
                            "message-data": {}
                        }
                    ],
                    "data": {}
                },
                {
                    "row_number": 4,
                    "errors": [
                        {
                            "code": "extra-value",
                            "column-number": 4,
                            "message": "Row 4 has an extra value in column 4",
                            "message-data": {}
                        }
                    ],
                    "data": {
                        "Name": "Catherine",
                        "Title": "",
                        "level": "9"
                    }
                },
                {
                    "row_number": 5,
                    "errors": [
                        {
                            "code": "blank-row",
                            "message": "Row 5 is completely blank",
                            "message-data": {}
                        }
                    ],
                    "data": {
                        "Name": "",
                        "Title": ""
                    }
                },
                {
                    "row_number": 6,
                    "errors": [],
                    "data": {
                        "Name": "Tony",
                        "Title": "Engineer",
                        "level": "10"
                    }
                }
            ],
            "whole_table_errors": []
        }
    ],
    "valid_row_count": 2,
    "invalid_row_count": 3
}
```