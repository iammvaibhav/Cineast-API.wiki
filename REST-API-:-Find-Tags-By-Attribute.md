## GET /api/v1/find/tags/by/{attribute}/{value}
Find tags for the given attribute value.

## Request Description
* attribute can be ```id```, ```name``` or ```matchingname```.
* value is the attribute value to look for.
* ```id``` : Find all the tags for the given id.
* ```name``` : Find all tags that are equal to the specified name.
* ```matchingname``` : Find all tags that match the specified name. For matching, case-insensitive a left and right side truncation comparison is used. The matching tags are returned in order of their expected relevance.


## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/tags/by/id/i_FmTdNWGCZwtF9efh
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
