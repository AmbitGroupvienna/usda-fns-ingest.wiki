Validation Output (Alpha)
Validation is outputting in json format, here’s roughly what it is outputting using Open API Specification.
```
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