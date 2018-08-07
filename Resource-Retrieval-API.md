Resources (objects & thumbnails) can be retrieved directly from cineast if they all are present at the same level in the objects directory specified in cineast config. Note that this folder structure is **NOT** used by both vitrivr-ng & vitrivr App and hence this resource retrieval API is not used by them. They require a separate server to host files for the required directory structure.

## Thumbnails Retrieval
**GET /api/v1/thumbnails/{id}**

Returns the thumbnail file for the provided segment id.

## Objects Retrieval
**GET /api/v1/objects/{id}**

Returns the object file for the provided object id.

## Note
This API will work only if `serveContent` is set to `true` in cineast config.