## GET /api/v1/find/segments/all/object/{id}
Find all segments for the given object id.

## Request Description
* ```id``` is the object id to get segments for.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/segments/all/object/i_FmTdNWGCZwtF9efh
```

## Example Response
```json
[
    {
        "segmentId": "i_FmTdNWGCZwtF9efh_1",
        "objectId": "i_FmTdNWGCZwtF9efh",
        "start": 0,
        "end": 0,
        "startabs": 0,
        "endabs": 0,
        "sequenceNumber": 1,
        "count": 1
    }
]
```

## Response Description
* Response will be a JSON Array containing result segments of type [`SegmentDescriptor`](Objects-Glossary#segmentdescriptor).

## Errors
* If ```id``` is not found then the response will be an empty array.