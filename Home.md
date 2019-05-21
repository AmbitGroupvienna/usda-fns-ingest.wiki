# FNS Data Validation Service: Developer Guide

The FNS Data Validation Service is an Application Program Interface (API) that lets users validate data from the FNS-742 form. It can process multiple entries of FNS-742 at once. In order to use this tool, users will need to format the data according to a specific standards and create an HTTP POST request to the API. Currently, both JSON and CSV formats can be accepted. Upon submitting the data, users will get a response as a JSON object with information on validation errors.  

Note: This API is currently in development. Please let us know if you encounter any problems or confusions when using it. [Your feedback](https://github.com/18F/usda-fns-ingest/issues) will help us make this tool better and more user-friendly.

### Sections

* Installation & [Deployment](Deployment)
* Using the FNS Validator Service
    - [Web UI](Web-UI)
    - [REST API](REST-API)
    - [Validation Output](Validation-Output)
    - [FNS 742 Field Mappings](FNS-742-Field-Mappings)
* [Modifying the FNS Validator Service](Modifying-the-FNS-Validator-Service)
* Recovering the FNS Validator Service