## GET /api/v1/find/segments/all/object/{id}
Find all segments for the given object id.

## Request Description
* ```id``` is the object id to get segments for.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/segments/all/object/i_FmTdNWGCZwtF9efh
```

## Example Response
```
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
* Response will be a JSON Array with all the segments.
* If ```id``` is not found then the response will be an empty array.
* ```start``` & ```end``` gives the start & end frame of a segment (both inclusive) wherever applicable else they will be 0.
* ```startabs``` & ```endabs``` gives the start & end time (in s) of a segment wherever applicable else they will be 0.
* ```sequenceNumber``` as the name suggests, tells the sequence number of the segment.
* ```count```, for video gives the number of video frames for the segment.
