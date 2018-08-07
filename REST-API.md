Cineast provides a REST API for checking server status, making queries & lookup for metadata & tags. 

## Key Points
* Only HTTP methods used are `GET` & `POST`.
* All POST requests expects a valid JSON Object in the body.
* All responses will be in JSON format.

## URLs
REST API consists of the following API endpoints for queries & lookups.

* [[Status Check|REST-API-:-Status-Check]] -`GET /api/v1/status`: Ping the server.

Find
* [[Objects by attribute|REST-API-:-Find-Object-By-Attribute]] - `GET /api/v1/find/object/by/{attribute}/{value}`: Find object by attribute & value.
* [[Objects by ids|REST-API-:-Find-Objects-By-IDs]] - `POST /api/v1/find/objects/by/id`: Find object by id.
* [[Object by type|REST-API-:-Find-Objects-By-Type]] - `GET /api/v1/find/objects/all/{type}`: Find objects by type.
* [[Segments by id|REST-API-:-Find-Segments-By-ID]] - `GET /api/v1/find/segments/all/object/{id}`: Find all segemnts by object id.
* [[Segments by ids|REST-API-:-Find-Segments-By-IDs]] - `POST /api/v1/find/segments/by/id`: Find segments by segment id.
* [[Similar Segments|REST-API-:-Find-Similar-Segments]] - `POST /api/v1/find/segments/similar`: Find similar segments (Similarity Query).
* [[Metadata by id|REST-API-:-Find-Metadata-By-ID]] - `GET /api/v1/find/metadata/by/id/{id}`: Find Metadata by object id.
* [[Metadata by ids|REST-API-:-Find-Metadata-By-IDs]] - `POST /api/v1/find/metadata/by/id`: Find Metadata for multiple object ids.
* [[Tags by attribute|REST-API-:-Find-Tags-By-Attribute]] - `GET /api/v1/find/tags/by/{attribute}/{value}`: Find tags by attribute.
* [[Tags by ids|REST-API-:-Find-Tags-By-IDs]] - `POST /api/v1/find/tags/by/id`: Find tags by object ids.
* [[All Tags|REST-API-:-Find-All-Tags]] - `GET /api/v1/find/tags/all`: Find all tags
