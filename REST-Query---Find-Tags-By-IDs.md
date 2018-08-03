## POST /api/v1/find/metadata/by/id
Find all the Tags with the given ids in the body.

## Request Description
* This request expects a JSON Object containing a list of all ids to search the Tags of and its model `IdsModel` is described below.
```
IdsModel : Object
{
  "ids": Array<String>
}
```
* The `ids` attribute is a JSON array containing all the object ID to search Tags of.

## Example Request using cURL
```
curl -X POST http://127.0.0.1:4567/api/v1/find/tags/by/id \
  -d '{
	"ids": ["i_FY2grSrjXYT7JJcN"]
}'
```

## Example Response
```
[
    {
        "id": "i_FY2grSrjXYT7JJcN",
        "name": " test name",
        "description": " test description"
    }
]
```

## Response Description
* Response will be a JSON Array with all the tag objects.
* If no tag is found for given attribute value, null is returned as a single object in JSON Array ```[ null ]```.