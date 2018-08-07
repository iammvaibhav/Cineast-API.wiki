Session API provides an interface to extract files by cineast stored locally in the server.

## URLs
Session API consists of the following API endpoints for managing session and starting extraction.

The base URL for Session API is `/api/v1/session`

* [Start Session](Start-Session) - `POST /api/v1/session/start`: Starts a session.
* [End Session](End-Session) - `GET /api/v1/session/end/{id}`: Ends a session.
* [Validate Session](Validate-Session) - `GET /api/v1/session/validate/{id}`: Validates a session.
* [Start Extraction](Start-Extraction) - `POST /api/v1/session/extract/start`: Starts an extraction.
* [End Extraction](End-Extraction) - `POST /api/v1/session/extract/end`: Ends the extraction.
* [New Extraction](New-Extraction) - `POST /api/v1/session/extract/new`: Send items to be extracted to Extraction Pipeline.