## POST /api/v1/find/segments/by/id
Find the segment details for the given segment ids provided in the body.

## Request Description
* This request expects a JSON Object of type [`IdList`](Objects-Glossary#idlist) which contains a list of all segment ids to search the details of.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/find/segments/by/id \
  -d '{
	"ids": ["a_Y4N7mO4SWaRW5v5A_25", "a_Y4N7mO4SWaRW5v5A_1"]
      }'
```

## Example Response
```
[
    {
        "segmentId": "a_Y4N7mO4SWaRW5v5A_25",
        "objectId": "a_Y4N7mO4SWaRW5v5A",
        "start": 8258,
        "end": 8331,
        "startabs": 215.693,
        "endabs": 217.62613,
        "sequenceNumber": 25,
        "count": 74
    },
    {
        "segmentId": "a_Y4N7mO4SWaRW5v5A_1",
        "objectId": "a_Y4N7mO4SWaRW5v5A",
        "start": 1,
        "end": 384,
        "startabs": 0,
        "endabs": 10.030122,
        "sequenceNumber": 1,
        "count": 384
    }
]
```

## Response Description
* Response will be a JSON Array with all the result objects of type [`SegmentDescriptor`](Objects-Glossary#segmentdescriptor).
* If no ```id``` is not found then the response will be an empty array.
