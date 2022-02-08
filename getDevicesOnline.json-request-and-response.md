# getDevicesOnline.json

Obtaining a list of active (online) devices authorized under the same account

## Request

The JSON object

```json
{"shash":":string:"}
```

Possible (alternative) query string
`https://localhost/getDevicesOnline.json?shash=string`

### Parameters

* _**shash**_ - session id (required)

## Response

### JSON_OK response

```json
{"result":"OK","devices":[":string:",...]}
```

* _**devices**_ - array of device names received

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE="}' -X POST https://localhost:8080/getDevicesOnline.json
{"result":"OK","devices":["user_pc","d1","d2"]}
```