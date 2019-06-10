The FNS Data Validation Service includes a simple web UI that allows a user to interactively upload files and see validation results. You can access the web UI on the instance where the validator is running at `https://{host-name}/data_ingest/api/validate/`.  This interface is for **testing only**.

## Input

Data can be submitted in either JSON or CSV format. Data needs to have keys (for JSON), column names (for CSV that match the following names on the second column from [this field mappings listing](FNS-742-Field-Mappings).  See [[Input]] for details.

### JSON format

If using JSON, the validation service expects a list of objects (dictionaries) with the fields as specified in the field mappings document.

```json
[
    {
        "state_id": "VA",
        "type_sfa_private": 0,
        "school_year_from": 2017,
        …
    },
    {
        "state_id": "PA",
        "type_sfa_private": 0,
        "school_year_from": 2017,
        …
    },
    …
]

```

Start with one set of data first (this is an array with one object/dictionary). You can see a [sample input in JSON format](https://github.com/18F/usda-fns-ingest/wiki/Input#JSON) in Input page.

* Go to `https://{host-name}/data_ingest/api/validate/`
* For “Media type:” Choose: `application/json`
* For “Content:” Paste in the JSON
* Click “Post”

### CSV format
If using CSV, a header row is expected before the data.  You can see a [sample input in CSV format](https://github.com/18F/usda-fns-ingest/wiki/Input#CSV) in Input page.

* Go to `https://{host-name}/data_ingest/api/validate/`
* For “Media type:” Choose: text/csv
* For “Content:” Paste in CSV
* Click “Post”

## Output

You can view the [validation output specification](Validation-Output) on how to read the output response.