JSON sub-protocol description
===============

Data exchange between devices is carried out according to the HTTP/2 protocol using the POST method. The contents of requests and responses are JSON objects. Both methods of passing parameters from the client to the server are available - as a URL string after the "?" (where it is possible or necessary) or/and in the content of the request as a string describing the JSON object. The server always responds with a JSON object in the content of the response).

A detailed description of the protocol is given in the [documentation](https://ilya2ik.github.io/wcwebcamclient_lib/_j_s_o_n_protocol_home.html) for the [wcWebCamClient](https://github.com/iLya2IK/wcwebcamclient_lib) library with examples of client-side implementation.
