## POST /api/v1/find/metadata/by/id
Find all the metadata objects with the given ids in the body.

## Request Description
* This request expects a JSON Object containing a list of all ids to search the metadata of and its model `IdsModel` is described below.
```
IdsModel : Object
{
  "ids": Array<String>
}
```
* The `ids` attribute is a JSON array containing all the object ID to search metadata of.

## Example Request using cURL
```
curl -X POST http://127.0.0.1:4567/api/v1/find/metadata/by/id \
  -d '{
	"ids": ["i_FmTdNWGCZwtF9efh"]
}'
```

## Example Response
```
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
* Response will be a JSON Array with all the metadata objects.
* If id is not found then the response will be an empty array.
* If id is found but no metadata then there will be one object in response with ```objectId``` equal to id, and ```domain```, ```key```, ```value``` will be empty strings. 
* Domain value tells the metadata domain (e.g. EXIF, IPTC, DC...)