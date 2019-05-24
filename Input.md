When using validation service, the `/data-ingest/validate` endpoint requires a `POST` body.  This body can either be in JSON format or in CSV format.

## Keys and Headers
The data will have keys (if JSON format) or headers (if CSV format).  These keys and headers are specified under the **New Name Used** columns in [[FNS 742 Field Mappings]].

## Single or Bulk

### JSON
The data can be a single object or an array of object.

#### Sample JSON POST body
TBD

### CSV
The data can be a single row or multiple rows.

#### Sample CSV POST body
TBD