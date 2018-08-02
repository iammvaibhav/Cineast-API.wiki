## GET /api/v1/find/object/by/{attribute}/{value}
Find the media object for the given attribute value.

## Request Description
* attribute can be ```id```, ```name``` or ```path```.
* value is the attribute value to look for.
* ```id``` : Find object with given id.
* ```name``` : Find object with given name.
* ```path``` : Find object with given path.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/object/by/id/i_iG9qUCIPLRWr8zvY
```

## Example Response
```
[
    {
        "objectId": "i_iG9qUCIPLRWr8zvY",
        "name": "Stunning Computer background 713.jpg",
        "path": "Stunning Computer background 713.jpg",
        "mediatype": "IMAGE",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/data/Stunning Computer background 713.jpg"
    }
]
```

## Response Description
* Response will be a JSON Array with only one result.
* If no result is found then objectId, name & path will be empty strings, mediatype will be UNKNOWN & contentURL will be the path to base directory.
* mediatype can be ```IMAGE```, ```VIDEO```, ```AUDIO```, ```MODEL3D``` or ```UNKNOWN```.
* contentURL is the path to the resource object.
