# getRecordData.json

Receiving blob data for a media record from the server.

## Request

The JSON object

```json
{"shash":":string:", "rid":integer}
```

Possible (alternative) query string
`https://localhost/getRecordData.json?shash=string&rid=integer`

### Parameters

* _**shash**_ - session id (required)
* _**rid**_ - the id of a media record (required). Value can be obtained with [getRecordCount.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordCount.json-request-and-response-format#sync-message) request

## Response

### JSON_OK response

Server returns a raw blob data for selected media record.

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","rid":34}' -X POST https://localhost:8080/getRecordData.json -o out.jpg
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 41480  100 41431  100    49   299k    363 --:--:-- --:--:-- --:--:--  302k
```