Session API provides an interface to extract files by cineast stored locally in the server.

## URLs
Session API consists of the following API endpoints for managing session and starting extraction.

The base URL for Session API is `/api/v1/session`

* [Start Session](Session-Start-Session) - `POST /api/v1/session/start`: Starts a session.
* [End Session](Session-End-Session) - `GET /api/v1/session/end/{id}`: Ends a session.
* [Validate Session](Session-Validate-Session) - `GET /api/v1/session/validate/{id}`: Validates a session.
* [Start Extraction](Session-Start-Extraction) - `POST /api/v1/session/extract/start`: Starts an extraction.
* [End Extraction](Session-End-Extraction) - `POST /api/v1/session/extract/end`: Ends the extraction.
* [New Extraction](Session-New-Extraction) - `POST /api/v1/session/extract/new`: Send items to be extracted to Extraction Pipeline.