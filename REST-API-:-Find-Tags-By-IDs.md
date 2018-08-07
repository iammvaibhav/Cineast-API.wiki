## POST /api/v1/find/metadata/by/id
Find all the Tags with the given ids in the body.

## Request Description
* This request expects a JSON Object of type [`IdList`](Objects-Glossary#idlist) which contains a list of all object ids to search the tags of.

## Example Request using cURL
```
curl -X POST http://127.0.0.1:4567/api/v1/find/tags/by/id \
  -d '{
	"ids": ["i_FY2grSrjXYT7JJcN"]
}'
```

## Example Response
```json
[
    {
        "id": "i_FY2grSrjXYT7JJcN",
        "name": " test name",
        "description": " test description"
    }
]
```

## Response Description
* Response will be a JSON Array containing all the result tags of type [`TAG`](Objects-Glossary#tag).
* If no tag is found for given attribute value, null is returned as a single object in JSON Array ```[ null ]```.