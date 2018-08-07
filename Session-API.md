Session API provides an interface to extract files by cineast stored locally in the server.

## URLs
Session API consists of the following API endpoints for managing session and starting extraction.

The base URL for Session API is `/api/v1/session`

* [[Start Session|Session-API-:-Start-Session]] - `POST /api/v1/session/start`: Starts a session.
* [[End Session|Session-API-:-End-Session]] - `GET /api/v1/session/end/{id}`: Ends a session.
* [[Validate Session|Session-API-:-Validate-Session]] - `GET /api/v1/session/validate/{id}`: Validates a session.
* [[Start Extraction|Session-API-:-Start-Extraction]] - `POST /api/v1/session/extract/start`: Starts an extraction.
* [[End Extraction|Session-API-:-End-Extraction]] - `POST /api/v1/session/extract/end`: Ends the extraction.
* [[New Extraction|Session-API-:-New-Extraction]] - `POST /api/v1/session/extract/new`: Send items to be extracted to Extraction Pipeline.