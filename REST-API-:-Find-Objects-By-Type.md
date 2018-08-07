## GET /api/v1/find/objects/all/{type}
Find all the media objects of the given type.

## Request Description
* ```type``` can be ```IMAGE```, ```VIDEO```, ```AUDIO``` or ```MODEL3D```.

## Example Request using cURL
```
curl -X GET http://localhost:4567/api/v1/find/objects/all/IMAGE
```

## Example Response
```json
[
    {
        "objectId": "i_A4sdAf4Wy89TQ84I",
        "name": "Stunning Computer background image for high definition display monitor 0711 - PaTBrNY HD Desktop Wallpaper.jpg",
        "path": "Stunning Computer background image for high definition display monitor 0711 - PaTBrNY HD Desktop Wallpaper.jpg",
        "mediatype": "IMAGE",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/dataStunning Computer background image for high definition display monitor 0711 - PaTBrNY HD Desktop Wallpaper.jpg"
    },
    {
        "objectId": "a_61QPdNnX61fNALKs",
        "name": "23 Cold Play - Hymn For The Weekend.mp3",
        "path": "23 Cold Play - Hymn For The Weekend.mp3",
        "mediatype": "AUDIO",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/data23 Cold Play - Hymn For The Weekend.mp3"
    },
    {
        "objectId": "m_OsY49EvXeTGNAPIZ",
        "name": "teddy.obj",
        "path": "teddy.obj",
        "mediatype": "MODEL3D",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/datateddy.obj"
    },
    {
        "objectId": "i_FmTdNWGCZwtF9efh",
        "name": "IMG_20180802_123604.jpg",
        "path": "IMG_20180802_123604.jpg",
        "mediatype": "IMAGE",
        "contentURL": "/home/vitrivr/vitrivr-ng/dist/dataIMG_20180802_123604.jpg"
    }
]
```

## Response Description
* Response will be a JSON Array containing all the object results of type [`MultimediaObjectDescriptor`](Objects-Glossary#multimediaobjectdescriptor).

## Note
* Current implementation is broken in the sense that it ignores the type value & returns all the objects of all types.