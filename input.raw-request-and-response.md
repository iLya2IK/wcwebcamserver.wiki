# input.raw

Receiving data stream from selected device.

## Request
JSON object in request content is not allowed. 
Query string
`https://localhost/input.raw?shash=string&device=string`

### Parameters

* _**shash**_ - session id (required)
* _**device**_ - selected device name (required). Value can be obtained with [getDevicesOnline.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getDevicesOnline.json-request-and-response) request

## Response

### JSON_OK response

Server open the data stream from selected device. The description of data stream format you can find [here](https://github.com/iLya2IK/wcwebcamserver/wiki/Data-stream-format)

## Example
```
> curl --http2 -k -X POST https://localhost:8080/input.raw?shash=ra5PNJRgzrqpwbfw8JvHIkWuxJE%3D&device=camera_device

```