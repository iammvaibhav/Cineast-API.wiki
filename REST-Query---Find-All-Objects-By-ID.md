## POST /api/v1/find/objects/by/id
Find all the media objects with the given ids in the body.

## Request Description
* This request expects a JSON Object containing a list of all ids to search object details of and its model `IdsModel` is described below.
```
IdsModel : Object
{
  "ids": Array<String>
}
```
* The `ids` attribute is a JSON array containing all the object ID to search segment object details of.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/find/objects/by/id \
  -d '{
	"ids": ["a_Y4N7mO4SWaRW5v5A", "a_jSyJAw8nqdFhdVJ8"]
}'
```

## Example Response
```
[
    {
        "objectId": "a_jSyJAw8nqdFhdVJ8",
        "name": "06. Cheap Thrills.mp3",
        "path": "06. Cheap Thrills.mp3",
        "mediatype": "AUDIO",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/data06. Cheap Thrills.mp3"
    },
    {
        "objectId": "a_Y4N7mO4SWaRW5v5A",
        "name": "75 - Jon Bellion - All Time Low.mp3",
        "path": "75 - Jon Bellion - All Time Low.mp3",
        "mediatype": "AUDIO",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/data75 - Jon Bellion - All Time Low.mp3"
    }
]
```

## Response Description
* Response will be a JSON Array with all the object results.