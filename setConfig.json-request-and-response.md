# setConfig.json

Send a set of configurations to server. Description of the server configuration you can find [here](https://github.com/iLya2IK/wcwebcamserver/wiki/server-config).

## Request

The JSON object

```json
{"shash":":string:","config":[{"kind":0,"fv":0.0},...]}
```

Possible (alternative) query string
`https://localhost/setConfig.json?shash=string&config=%5Bobject_array%5D`

### Parameters

* _**shash**_ - session id (required)
* _**config**_ - array of sent configurations
* _**kind**_ - integer id of a specific configuration
* _**fv**_  - current value for a specific configuration that applied for account

## Response

### JSON_OK response

```json
{"result":"OK"}
```

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","config":[{"kind":1,"fv":1.0},{"kind":4,"fv":100}]}' -X POST https://localhost:8080/setConfig.json
{"result":"OK"}
```