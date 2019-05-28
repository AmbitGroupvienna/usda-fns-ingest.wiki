When using validation service, the `/data-ingest/validate` endpoint requires a `POST` body.  This body can either be in JSON format or in CSV format.

## Keys and Headers
The data will have keys (if JSON format) or headers (if CSV format).  These keys and headers are specified under the **New Name Used** columns in [[FNS 742 Field Mappings]].

## Single or Bulk

### JSON
The data will be an array of a single object.

#### Sample JSON POST body
TBD

### CSV
The data will have a header and a single row.

#### Sample CSV POST body
TBD