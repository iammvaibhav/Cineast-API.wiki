## POST /api/v1/session/start
Start a session

## Request Description
* This request expects a JSON Object of type [`StartSessionMessage`](Objects-Glossary#startsessionmessage) containing credentials.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/session/start \
  -d '{
	"credentials": {
          "username": "vaibhav",
          "password": "vaibhav"
	}
}'
```

## Example Response
```json
{
    "validUntil": 1533729867,
    "type": "ADMIN",
    "sessionId": "51ce1e7e-e611-4748-994a-057baddb8be6"
}
```

## Response Description
* Response will be of the type [`SessionState`](Objects-Glossary#sessionstate) and contains the state about the session.