## GET /api/v1/find/tags/all
Find all tags

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/tags/all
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
* If no tag is found, null is returned as a single object in JSON Array ```[ null ]```.