the page is under construction

# JSON sub-protocol description
Data exchange between devices is carried out according to the HTTP/2 protocol using the POST method. The contents of requests and responses are JSON objects. Both methods of passing parameters from the client to the server are available - as a URL string after the "?" (where it is possible or necessary) or/and in the content of the request as a string describing the JSON object. The server always responds with a JSON object in the content of the response (excluding the [getRecordData.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordData.json-request-and-response) request).
 
The following requests are allowed

* [authorize.json](https://github.com/iLya2IK/wcwebcamserver/wiki/authorize.json-request-and-response)
* [addRecord.json](https://github.com/iLya2IK/wcwebcamserver/wiki/addRecord.json-request-and-response)
* [addMsgs.json](https://github.com/iLya2IK/wcwebcamserver/wiki/addMsgs.json-request-and-response-format)
* [getRecordMeta.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordMeta.json-request-and-response)
* [getRecordData.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordData.json-request-and-response)
* [getRecordCount.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordCount.json-request-and-response)
* [deleteRecords.json](https://github.com/iLya2IK/wcwebcamserver/wiki/deleteRecords.json-request-and-response)
* [getMsgs.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getMsgs.json-request-and-response) 
* [getMsgsAndSync.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getMsgsAndSync.json-request-and-response) 
* [getDevicesOnline.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getDevicesOnline.json-request-and-response) 
* [getConfig.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getConfig.json-request-and-response)   
* [setConfig.json](https://github.com/iLya2IK/wcwebcamserver/wiki/setConfig.json-request-and-response) 
* [heartBit.json](https://github.com/iLya2IK/wcwebcamserver/wiki/heartBit.json-request-and-response) 

Streaming
* [output.raw](https://github.com/iLya2IK/wcwebcamserver/wiki/output.json-request-and-response) 
* [input.raw](https://github.com/iLya2IK/wcwebcamserver/wiki/input.json-request-and-response) 

[Example of protocol application and possible message format for a client-server application](https://github.com/iLya2IK/webcamdevice)
