## POST /api/v1/find/objects/by/id
Find all the media objects with the given ids in the body.

## Request Description
* This request expects a JSON Object of type [`IdList`](Objects-Glossary#idlist) which contains a list of all object ids to search the metadata of.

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
* Response will be a JSON Array containing all the result objects of type [`MultimediaObjectDescriptor`](Objects-Glossary#multimediaobjectdescriptor).