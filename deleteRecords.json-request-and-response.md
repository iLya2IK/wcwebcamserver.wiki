# deleteRecords.json

Delete specified media records from server.

## Request

The JSON object

```json
{"shash":":string:", "records":[integer_array]}
```

Possible (alternative) query string
`https://localhost/getRecordData.json?shash=string&records=%5Binteger_array%5D`

### Parameters

* _**shash**_ - session id (required)
* _**records**_ - an array of integers, each element of which is a media record ID (required). Media record Ids can be obtained using [getRecordCount.json](https://github.com/iLya2IK/wcwebcamserver/wiki/getRecordCount.json-request-and-response) request. if the array contains a negative number, the server in addition will delete all records that have a timestamp older than the oldest record passed with the request. 

## Response

### JSON_OK response

```json
{"result":"OK"}
```

### JSON_BAD response
[JSON_BAD response format and description of error codes](https://github.com/iLya2IK/wcwebcamserver/wiki/JSON_BAD-response-format-and-description-of-error-codes) 

## Example
The following records exist on the server:

<table>
<thead>
  <tr>
    <th>rid<br></th>
    <th>stamp</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>30</td>
    <td>2022-02-07 12:29:32</td>
  </tr>
  <tr>
    <td>32</td>
    <td>2022-02-07 12:30:00</td>
  </tr>
  <tr>
    <td>33</td>
    <td>2022-02-07 13:00:00</td>
  </tr>
  <tr>
    <td>34</td>
    <td>2022-02-07 13:30:00</td>
  </tr>
  <tr>
    <td>40</td>
    <td>2022-02-07 14:00:00</td>
  </tr>
  <tr>
    <td>42</td>
    <td>2022-02-07 14:30:00</td>
  </tr>
</tbody>
</table>

```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","records":[40]}' -X POST https://localhost:8080/deleteRecords.json
{"result":"OK"}
```

After the request, the following records remained on the server:

<table>
<thead>
  <tr>
    <th>rid<br></th>
    <th>stamp</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>30</td>
    <td>2022-02-07 12:29:32</td>
  </tr>
  <tr>
    <td>32</td>
    <td>2022-02-07 12:30:00</td>
  </tr>
  <tr>
    <td>33</td>
    <td>2022-02-07 13:00:00</td>
  </tr>
  <tr>
    <td>34</td>
    <td>2022-02-07 13:30:00</td>
  </tr>
  <tr>
    <td>42</td>
    <td>2022-02-07 14:30:00</td>
  </tr>
</tbody>
</table>

```
> curl --http2 -k -d '{"shash":"ra5PNJRgzrqpwbfw8JvHIkWuxJE=","records":[-1,34,32]}' -X POST https://localhost:8080/deleteRecords.json
{"result":"OK"}
```

After the last request, the following records remained on the server:

<table>
<thead>
  <tr>
    <th>rid<br></th>
    <th>stamp</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>33</td>
    <td>2022-02-07 13:00:00</td>
  </tr>
  <tr>
    <td>42</td>
    <td>2022-02-07 14:30:00</td>
  </tr>
</tbody>
</table>