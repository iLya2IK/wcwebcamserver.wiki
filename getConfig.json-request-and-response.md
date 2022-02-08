# getConfig.json

Receiving a set of configurations from server. Description of the server configuration you can find [here](https://github.com/iLya2IK/wcwebcamserver/wiki/server-config).

## Request

The JSON object

```json
{"shash":":string:"}
```

Possible (alternative) query string
`https://localhost/getConfig.json?shash=string`

### Parameters

* _**shash**_ - session id (required)

## Response

### JSON_OK response

```json
{"config":[{"kind":0,"descr":":string:","miv":0.0,"mav":0.0,"dv":0.0,"fv":0.0},...],"result":"OK"}
```

* _**config**_ - the array of configurations received
* _**kind**_ - the integer id of a specific configuration
* _**descr**_  - description for a specific configuration
* _**miv**_  - minimum allowed value for a specific configuration
* _**mav**_  - maximum allowed value for a specific configuration
* _**dv**_  - default value for a specific configuration
* _**fv**_  - current value for a specific configuration that applied for account

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE="}' -X POST https://localhost:8080/getConfig.json
{"config":[{"kind":1,"descr":"old records timeout (days)","miv":4.0E-003,"mav":1.68E+002,"dv":3.0E+001,"fv":3.0E+001},{"kind":2,"descr":"dead sessions timeout (minutes)","miv":3.0E+000,"mav":3.0E+001,"dv":1.0E+001,"fv":1.0E+001},{"kind":3,"descr":"max requests for session","miv":2.0E+002,"mav":1.0E+004,"dv":1.5E+003,"fv":1.5E+003},{"kind":4,"descr":"max reqs per min for session","miv":2.0E+001,"mav":2.0E+002,"dv":5.0E+001,"fv":5.0E+001}],"result":"OK"}
```