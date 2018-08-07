## POST /api/v1/find/metadata/by/id
Find all the metadata objects with the given ids in the body.

## Request Description
* This request expects a JSON Object of type [`IdList`](Objects-Glossary#idlist) which contains a list of all object ids to search the metadata of.

## Example Request using cURL
```
curl -X POST http://127.0.0.1:4567/api/v1/find/metadata/by/id \
  -d '{
	"ids": ["i_FmTdNWGCZwtF9efh"]
}'
```

## Example Response
```json
[
    {
        "objectId": "i_FmTdNWGCZwtF9efh",
        "domain": "EXIF",
        "key": "latitude",
        "value": "23.458228"
    },
    {
        "objectId": "i_FmTdNWGCZwtF9efh",
        "domain": "EXIF",
        "key": "longitude",
        "value": "78.382764"
    }
]
```

## Response Description
* Response will be a JSON Array containing all the result metadata objects of type [`MultimediaMetadataDescriptor`](Objects-Glossary#multimediametadatadescriptor).
* If `id` is not found then the response will be an empty array.
* If `id` is found but no metadata then there will be one object in response with `objectId` equal to id, and `domain`, `key`, `value` will be empty strings. 