# authorize.json

Authorizes the device on the server under the specified account. 
## Request

The JSON object

```json
{"name":":string:", "pass":":string:", "device":":string:"}
```

Possible (alternative) query string
`https://localhost/authorize.json?name=string&pass=string&device=string`

### Parameters

* _**name**_ - the name of user's account (required)
* _**pass**_ - the password for user's account (required)
* _**device**_ - device name - a unique value within one account to identify the target and source of the message - usually the device's mac address (required)

## Response

### JSON_OK response

```json
{"shash":":string:", "result":"OK"}
```
* _**shash**_ - new session id returned

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
```
> curl --http2 -k -d '{"name":"user","pass":"111","device":"user_pc"}' -X POST https://localhost:8080/authorize.json
{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","result":"OK"}
```
