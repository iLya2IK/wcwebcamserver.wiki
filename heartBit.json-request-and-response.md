# heartBit.json

Sends a "heart beat" message to refresh session state. After a certain time, the server deletes sessions if they do not send messages (for details, see the [article](https://github.com/iLya2IK/wcwebcamserver/wiki/getConfig.json-request-and-response)). If the client needs to maintain a background connection to the server, "heart beat" messages must be sent periodically. 

## Request

The JSON object

```json
{"shash":":string:"}
```

Possible (alternative) query string
`https://localhost/heartBit.json?name=string&shash=string

### Parameters

* _**shash**_ - new session id returned(required)

## Response

### JSON_OK response

```json
{"result":"OK"}
```

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE="}' -X POST https://localhost:8080/heartBit.json
{"result":"OK"}
```