## GET /api/v1/status
Ping the cineast server and returns the ping status

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/status
```

## Example Response
```json
{
    "status": "UNKNOWN",
    "messageType": "PING"
}
```

## Response Description
* Response will be of type [`PingResponse`](Objects-Glossary#pingresponse) and will contain the status.