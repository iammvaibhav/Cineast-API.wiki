## POST /api/v1/session/extract/start
Start an extraction

## Request Description
* This request doesn't expect any JSON Object as of now. A blank JSON Object is to be supplied for syntax reasons.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/session/extract/start \
  -d '{}'
```

## Example Response
```json
{
    "validUntil": -1,
    "type": "UNAUTHENTICATED",
    "sessionId": ""
}
```

## Response Description
* Response will be of the type [`SessionState`](Objects-Glossary#sessionstate) and contains the state about the session.