## GET /api/v1/find/metadata/by/id/{id}
Find metadata for the given object id.

## Request Description
* ```id``` is the object id to search metadata for.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/metadata/by/id/i_FmTdNWGCZwtF9efh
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
* Response will be a JSON Array containing all the result metadata objects of type [`MultimediaObjectDescriptor`](Objects-Glossary#multimediametadatadescriptor).
* If `id` is not found then the response will be an empty array.
* If `id` is found but no metadata then there will be one object in response with `objectId` equal to id, and ```domain```, ```key```, ```value``` will be empty strings. 
