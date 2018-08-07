## Message Type
`Q_NESEG`

## Description
Makes a lookup for the [`SegmentDescriptors`](https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#segmentdescriptor) that are neighbors of the provided segment ID.

## Request Description
* <code><a href="https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#neighboringsegmentquery">NeighboringSegmentQuery</a></code> message is to be sent.


## Example Request Message
```json
{
  "segmentId": "i_iG9qUCIPLRWr8zvY_1",
  "count": 4,
  "messageType": "Q_NESEG"
}
```

## Example Response Messages
```json
{
  "queryId": "f3fed426-5712-4246-afa7-e3b82183640c",
  "messageType": "QR_START"
}

{
  "content" :[ ],
  "queryId":"f3fed426-5712-4246-afa7-e3b82183640c",
  "messageType":"QR_SEGMENT"
}

{
  "queryId": "f3fed426-5712-4246-afa7-e3b82183640c",
  "messageType": "QR_END"
}
```

## Response Description
* 3 messages will be recieved in the order - <code><a href="https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#querystart">QueryStart</a></code>, <code><a href="https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#segmentqueryresult">SegmentQueryResult</a></code> followed by <code><a href="https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#queryend">QueryEnd</a></code>.
* Neighboring Segment result will be in <code><a href="https://github.com/iammvaibhav/Cineast-API/wiki/Objects-Glossary#segmentqueryresult">SegmentQueryResult</a></code>.

[`Link Text`](Objects-Glossary#queryterm)