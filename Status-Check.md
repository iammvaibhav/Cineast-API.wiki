## GET /api/v1/status
Ping the cineast server and returns the ping status

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/status
```

## Example Response
```
{
    "status": "UNKNOWN",
    "messageType": "PING"
}
```

## Response Description
* Status can be ```UNKNOWN```, ```OK``` or ```ERROR```
* messageType is ```PING```