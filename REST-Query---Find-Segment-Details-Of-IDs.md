## POST /api/v1/find/segments/by/id
Find the segment details for the given segment ids provided in the body.

## Request Description
* This request expects a JSON Object containing a list of all ids to search segment details of and its model `IdsModel` is described below.
```
IdsModel : Object
{
  "ids": Array<String>
}
```
* The `ids` attribute is a JSON array containing all the segment ID to search segment details of.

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
* Response will be a JSON Array with all the segments queried.
* If no ```id``` is not found then the response will be an empty array.
* ```start``` & ```end``` gives the start & end frame of a segment (both inclusive) wherever applicable else they will be 0.
* ```startabs``` & ```endabs``` gives the start & end time (in s) of a segment wherever applicable else they will be 0.
* ```sequenceNumber``` as the name suggests, tells the sequence number of the segment.
* ```count```, for video gives the number of video frames for the segment.
