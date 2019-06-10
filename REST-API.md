# API

FNS Data Validation Service is available via a RESTful API.

See [[Input]] for details on how to put together the file for validation.  The service currently accepts two `Content-Type`: `application/json` and `text/csv`.  `Content-Type` header is required for the request.

See [[Validation Output]] to interpret the response from this request.

## Validate

`POST` to `/data_ingest/api/validate/` to apply your app's validator
to a payload.  This will not save the data submitted, but will provide 
error information.

### Validate JSON data - `Content-Type`: `application/json`

See details on [how to put a JSON Input together](https://github.com/18F/usda-fns-ingest/wiki/Input#JSON).

```bash
~$ curl -X POST -H "Content-Type: application/json" -d @test_cases.json https://usda-fns-ingestor.app.cloud.gov/data_ingest/api/validate/
```

```bash    
~$ curl -X POST -H "Content-Type: application/json" -d @test_cases.json http://localhost:8000/data_ingest/api/validate/
```

or, in Python,

```python
url = 'https://usda-fns-ingestor.app.cloud.gov/data_ingest/api/validate/'
# or url = 'http://localhost:8000/data_ingest/api/validate/'
import requests
import json
with open('test_cases.json') as infile:
    content = json.load(infile)
resp = requests.post(url, json=content)
resp.json()
```

### Validate CSV data - `Content-Type`: `text/csv`

See details on [how to put a CSV Input together](https://github.com/18F/usda-fns-ingest/wiki/Input#CSV).

```bash 
~$ curl -X POST -H "Content-Type: text/csv" --data-binary @usda_cases.csv https://usda-fns-ingestor.app.cloud.gov/data_ingest/api/validate/
```

```bash   
~$ curl -X POST -H "Content-Type: text/csv" --data-binary @usda_cases.csv http://localhost:8000/data_ingest/api/validate/
```
    
or, in Python,

```python
import requests
url = 'https://usda-fns-ingestor.app.cloud.gov/data_ingest/api/validate/'
# or url = 'http://localhost:8000/data_ingest/api/validate/'
with open('test_cases.csv') as infile:
    content = infile.read()
resp = requests.post(url, data=content, headers={"Content-Type": "text/csv"})
resp.json()
```