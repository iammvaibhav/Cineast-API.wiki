## GET /api/v1/session/end/{id}
End a session

## Request Description
* `id` is the session id of the session to end.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/session/end/51ce1e7e-e611-4748-994a-057baddb8be6
```

## Example Response
```json
{
    "validUntil": -1,
    "type": "UNAUTHENTICATED",
    "sessionId": "51ce1e7e-e611-4748-994a-057baddb8be6"
}
```

## Response Description
* Response will be of the type [`SessionState`](Objects-Glossary#sessionstate) and contains the current state about the session.