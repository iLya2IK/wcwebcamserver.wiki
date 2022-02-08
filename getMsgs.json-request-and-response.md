# getMsgs.json

Receiving messages from the server.

## Request

The JSON object

```json
{"shash":":string:", "stamp":":string:"}
```

Possible (alternative) query string
`https://localhost/getMsgs.json?shash=string&stamp=string`

### Parameters

* _**shash**_ - session id (required)
* _**stamp**_ - the timestamp of the last received message. The server will send all messages that arrived later (not include) than the given timestamp, otherwise all messages will be resent from the last [sync message](https://github.com/iLya2IK/wcwebcamserver/wiki/addMsgs.json-request-and-response-format#sync-message) (optional)

## Response

### JSON_OK response

```json
{"msgs":[{"msg":":string:","device":":string:","stamp":":string:","params":object},...],"result":"OK"}
```

* _**msgs**_ - the array of messages received
* _**msg**_ - the name of the message inside the internal logic of your client-server application
* _**target**_  - message emitter device name.
* _**params**_  - message parameters inside the internal logic of your client-server application
* _**stamp**_  - the timestamp of the message. The timestamp is in a format determined by the server and may not match the client's local settings.

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE="}' -X POST https://localhost:8080/getMsgs.json
{"msgs":[{"msg":"1","device":"dev1","params":{},"stamp":"2022-02-07 12:28:35"},{"msg":"2","device":"dev2","params":{},"stamp":"2022-02-07 14:00:00"}],"result":"OK"}

> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","stamp":"2022-02-07 12:28:35"}' -X POST https://localhost:8080/getMsgs.json
{"msgs":[{"msg":"2","device":"dev2","params":{},"stamp":"2022-02-07 14:00:00"}],"result":"OK"}

> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","msg":"sync"}' -X POST https://localhost:8080/addMsgs.json
{"result":"OK"}

> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE="}' -X POST https://localhost:8080/getMsgs.json
{"msgs":[],"result":"OK"}
```