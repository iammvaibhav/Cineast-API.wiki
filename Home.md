## Overview

Cineast API allows you to query media from Cineast. There are two API's available through which you can query - REST & WebSocket. Apart from querying, you can also use the Session based API or Add Media API to extract media files. Cineast API also works on secured protocol when configured.

## Default Base URL

The default base URL for Cineast API is **{protocol}://{address}/{context}/{version}/**

**protocol** can be http/https/ws/wss  
**address** is where the Cineast server is running  
**context** is api  
**version** is v1

## Notes
* For this documentation, we'll assume Cineast server to be hosted locally at port 4567.
* Sample requests are presented using cURL.
* All responses will be in JSON format.

## API
The whole API is broadly divided into **REST API**, **WebSocket API**, & **Session API**.
* [[REST API|REST-API]]: Use HTTP for querying & metadata/tags lookup.
* [[WebSocket API|WebSocket-API]]: Use web socket protocol for different queries.
* [[Session API|Session-API]]: Used for file extraction.

Apart from this, an **Add Media API** to remotely extract files is also available and is documented [here](Add-Media-API).

You can also retrieve objects and thumbnails from cineast server itself using **Resoure Retrieval API** if they all reside within the same directory at the same level and API for the same is documented [here](Resource-Retrieval-API).
