## POST /api/v1/session/extract/new
Sends a new extraction request

## Request Description
* This request expects a JSON Object of type [`ExtractionContainerMessage`](Objects-Glossary#extractioncontainermessage) containing details about the objects to be extracted.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/session/extract/new \
  -d '{
  "items": [
    {
      "object": {
        "name": "nameOne",
        "path": "test/one.png"
      },
      "metadata": [
        {
          "domain": "Web",
          "key": "key",
          "value": "testval"
        }
      ],
      "uri": "file:///home/test/one.png"
    },
    {
      "object": {
        "name": "nameTwo",
        "mediatype": "IMAGE"
      },
      "metadata": [
        {
          "domain": "Web",
          "key": "key",
          "value": "testval"
        }
      ],
      "uri": "file:///two.jpg"
    }
  ]
}'
```

## Example Response
```javascript
{
    "validUntil": -1,
    "type": "UNAUTHENTICATED",
    "sessionId": ""
}
```

## Response Description
* Response will be of the type [`SessionState`](Objects-Glossary#sessionstate) and contains the state about the session.
* All the objects specified will be added to cineast extraction pipeline.