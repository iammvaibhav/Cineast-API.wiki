## Message Type
`PING`

## Description
Pings the server and returns the status message.

## Request Message Model
```
PingMessage : Object
{
  "messageType": "PING"
}
```
## Example Request Message
```
{
  "messageType": "PING"
}
```

## Example Response Message
```
{
  "status": "OK",
  "messageType": "PING"
}
```

## Response Message Model
```
PingResponse: Object
{
  "status": Enum<PingStatus>
  "messageType": "PING"
}

PingStatus: Enum
{
 OK, UNKNOWN, ERROR
}
```