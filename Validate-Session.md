## GET /api/v1/session/validate/{id}
Validates a session

## Request Description
* `id` is the session id of the session to validate.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/session/validate/51ce1e7e-e611-4748-994a-057baddb8be6
```

## Example Response
```
{
    "validUntil": -1,
    "type": "UNAUTHENTICATED",
    "sessionId": "51ce1e7e-e611-4748-994a-057baddb8be6"
}
```

## Response Description
* Response will be of the type [`SessionState`](Objects-Glossary#sessionstate) and contains the current state about the session.