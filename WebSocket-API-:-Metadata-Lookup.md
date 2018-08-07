## Message Type
[`M_LOOKUP`](Message-Type-Glossary#m_lookup)

## Description
Make a lookup for the [`MultimediaMetadataDescriptors`](Objects-Glossary#multimediaobjectdescriptor) for the requested objects

## Request Description
* A [`MetadataLookup`](https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#metadatalookup) message is to be sent for metadata lookup.


## Example Request Message
```json
{
  "objectids": [ "i_FmTdNWGCZwtF9efh" ],
  "domains": [ "EXIF" ],
  "messageType": "M_LOOKUP"
}
```

## Example Response Message
```json
{
  "content":[
    {
      "objectId":"i_FmTdNWGCZwtF9efh",
      "domain":"EXIF",
      "key":"latitude",
      "value":"23.458228"
    },
    {
      "objectId":"i_FmTdNWGCZwtF9efh",
      "domain":"EXIF",
      "key":"longitude",
      "value":"78.382764"
    }
  ],
  "queryId":"",
  "messageType":"QR_METADATA"
}
```

## Response Description
* A single response message of type [`MetadataQueryResult`](Objects-Glossary#metadataqueryresult) will be received which contains the queried [`MultimediaMetadataDescriptors`](Objects-Glossary#multimediametadatadescriptor) objects.