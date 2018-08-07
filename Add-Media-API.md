## GET /api/v1/extractFiles
The Add Media API is used to upload files to the cineast server and request to extract them. This API differs from Session-based extraction API in the sense that it does not require the files to be present locally. Users can upload multiple files at once of the **SAME** type (viz `IMAGE`, `VIDEO`, `AUDIO`, `MODEL3D`) along with the metadata if any.

## Request Description
* Request should be of type `multipart/form-data`.
* A header `media_type` needs to be specified which tells the [`MediaType`](Objects-Glossary#mediatype) of all the files.
* Files to be extracted should be uploaded with filename as their key.
* A key `extract_config` should be specified along with the file having a JSON object of the type [`ExtractionContainerMessage`](Objects-Glossary#extractioncontainermessage).

## Response Description
* Files will be uploaded & extracted. Uploaded files & Thumbnails will be placed in the appropriate directories specified in cineast config.
* A string will be received which says `Files submitted for extraction`.

## Note
* This API is experimental & is only present in the [gsoc-2018 branch of cineast](https://github.com/vitrivr/cineast/tree/gsoc-2018).
* Result of a malformed request is undefined.
* This API puts objects & thumbnails into specific media folders inside the folder specified in cineast config. This folder structure is currently being used by both vitrivr-ng & vitrivr App.
* For more details on how to setup server for using this API, refer to the [pull request](https://github.com/vitrivr/cineast/pull/65).