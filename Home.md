the page is under construction

# JSON sub-protocol description
Data exchange between devices is carried out according to the HTTP/2 protocol using the POST method. The contents of requests and responses are JSON objects. Both methods of passing parameters from the client to the server are available - as a URL string after the "?" (where it is possible or necessary) or/and in the content of the request as a string describing the JSON object. The server always responds with a JSON object in the content of the response (excluding the "getRecordData.json" request).
 
The following requests are allowed

* [authorize.json](https://github.com/iLya2IK/wcwebcamserver/wiki/authorize.json-request-and-response)
* addRecord.json
* [addMsgs.json](https://github.com/iLya2IK/wcwebcamserver/wiki/addMsgs.json-request-and-response-format)
* [getRecordMeta.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordMeta.json-request-and-response-format)
* [getRecordData.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordData.json-request-and-response-format)
* [getRecordCount.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordCount.json-request-and-response)
* deleteRecords.json
* [getMsgs.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getMsgs.json-request-and-response) 
* getDevicesOnline.json
* getConfig.json  
* setConfig.json
* heartBit.json
