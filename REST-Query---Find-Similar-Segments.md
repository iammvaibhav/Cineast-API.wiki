## POST /api/v1/find/segments/similar
Find all the similar segments for the similarity query provided in the request body.

## Request Description
* Similarity Query message model:
```
|-----------------------------------------|
|  SimilarityQuery : Object               |
|  {                                      |
|    "containers": Array<QueryComponent>, |
|    "config": QueryConfig               |
|  }                                      |
|-----------------------------------------|


QueryComponent : Object
{
  "terms": Array<QueryTerm>
}

QueryTerm : Object
{
  "type": QueryTermType
  "data": String
  "categories": Array<String>
}

QueryTermType : Enum
{
  IMAGE, AUDIO, MOTION, MODEL3D, LOCATION, TIME, TEXT, TAG
}

QueryConfig : Object
{
  "queryId": String
  "hints": Array<Hints>
}

Hints : Enum {
  exact, inexact, lsh, ecp, mi, pq, sh, va, vaf, vav, sequential, empirical
}
```
* `config` attribute in `SimilarityQuery`, `queryId` & `hints` in `QueryConfig` are optional and can be omitted.
* QueryTerm Object ```data``` format:

QueryTermType | data
--- | ---
IMAGE | <ul><li>Must be a valid Data URI.</li><li>Format : "data:image/png;base64,**base64String**".</li><li>**base64String** to be replaced with actual image base64 data.</li></ul>
AUDIO | <ul><li>Must be a valid Data URI.</li><li>Format : "data:audio/wav;base64,**base64String**".</li><li>**base64String** to be replaced with actual audio3 base64 data.</li><li>Only wav audio is currently supported.</li><li>Audio settings **must** be 22050Hz sample rate, Mono channel, 16bit PCM.</li></ul>
MOTION | <ul><li>Must be a valid Data URI.</li><li>Format : "data:application/json;base64,**base64String**".</li><li>**base64String** to be replaced with actual motion base64 data which is a JSON object of model MotionDataModel described below.</li></ul><pre>MotionDataModel : Object <br>{<br>&nbsp;&nbsp;"foreground" : Array&lt;Path&gt;,<br>&nbsp;&nbsp;"background" : Array&lt;Path&gt;<br>}<br><br>Path : Object <br>{<br>&nbsp;&nbsp;"path": Array&lt;Point&gt;<br>}<br><br>Point : Object<br>{<br>&nbsp;&nbsp;"x": Float<br>&nbsp;&nbsp;"y": Float<br>}</pre> <ul><li>`x` is relative X position ranging from 0 for extreme left to 1 for extreme right.</li><li>`y` is relative Y position ranging from 0 for extreme top to 1 for extreme bottom.</li><ul>
MODEL3D | <ul><li>Supports two types of data - either the JSV4 JSON format for Meshes OR a valid image (for 2D sketch to 3D model lookup).<br><ol><li>JSV4 JSON format<br><ul><li>Must be a valid Data URI.</li><li>Format : "data:application/3d-json;base64,**base64String**".</li><li>**base64String** to be replaced with valid 3D Model data. The **base64String** gets parsed into 3D Mesh and treated as Geometry JSON used by the Three.js JavaScript library.</li></ul></li><li>2D sketch to 3D model lookup<br><ul><li>Must be a valid Data URI.</li><li>Format : "data:image/png;base64,**base64String**".</li><li>**base64String** to be replaced with actual image base64 data.</li></ul></li></ol></li>
LOCATION | <ul><li>data is a JSON object with model described below</li><li>Latitude value must lie between [-90,90]</li><li>Longitude value must lie between [-180,180)</li></ul><pre>LocationDataModel : Object <br>{<br>&nbsp;&nbsp;"latitude" : Float,<br>&nbsp;&nbsp;"longitude" : Float<br>}</pre>
TIME | <ul><li>The data must be a string which represents a valid instant in UTC. It is parsed using [Instant#parse](https://docs.oracle.com/javase/8/docs/api/java/time/Instant.html#parse-java.lang.CharSequence-).</li></ul>
TEXT | <ul><li>The data must be a string, the text to search for.</li></ul>
TAG | <ul><li>Must be a valid Data URI.</li><li>Format : "data:application/json;base64,**base64String**".</li><li>**base64String** to be replaced with actual base64 data which is an array of JSON object of model TagModel described below.</li></ul><pre>TagModel : Object <br>{<br>&nbsp;&nbsp;"id" : String,<br>&nbsp;&nbsp;"name": String,<br>&nbsp;&nbsp;"description": String,<br>&nbsp;&nbsp;"weight": Float<br>}</pre><ul><li>id attribute is required but others can be omitted.</li><li>default value of weight if not supplied is 1.0</li><ul>

* QueryTerm Object ```categories```:

The categories are the collection of features to search for. They can be found [here](https://github.com/vitrivr/cineast/blob/master/cineast.json). All the nodes in `features` block in `retriever` block are categories with subnodes being the the features belonging to that particular category.

## Example Request using cURL
```
curl -X POST \
  http://localhost:4567/api/v1/find/segments/similar \
  -H 'Content-Type: application/json' \
  -d '{
   "containers":[
      {
         "terms":[
            {
               "categories":[
                  "globalcolor",
                  "localcolor",
                  "quantized",
                  "edge"
               ],
               "data":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAASwAAAEsCAYAAAB5fY51AAAABHNCSVQICAgIfAhkiAAAA/BJREFUeJzt1EENACEQwMDjPK5/KWCBH2kyo6CvrpnZH0DA/zoA4JZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZBgWkGFYQIZhARmGBWQYFpBhWECGYQEZhgVkGBaQYVhAhmEBGYYFZByqbwRWgrbyBwAAAABJRU5ErkJggg\u003d\u003d",
               "type":"IMAGE"
            }
         ]
      }
   ]
}'
```

## Example Response
```
{
    "categories": [
        "edge",
        "localcolor",
        "quantized",
        "globalcolor"
    ],
    "results": [
        {
            "content": [
                {
                    "key": "i_iG9qUCIPLRWr8zvY_1",
                    "value": 0.11978081593584977
                },
                {
                    "key": "i_FY2grSrjXYT7JJcN_1",
                    "value": 0.11751598008261431
                },
                {
                    "key": "i_B4629NLw9Lgp5to6_1",
                    "value": 0.10948893232330605
                },
                {
                    "key": "i_xzlhDn9baGyQdmAn_1",
                    "value": 0.09837846223645927
                },
                {
                    "key": "i_dfPuM6Tvih4K7YDD_1",
                    "value": 0.09676950778600504
                },
                {
                    "key": "i_ezec2nn4mynGHSes_1",
                    "value": 0.06673670331206681
                },
                {
                    "key": "i_A4sdAf4Wy89TQ84I_1",
                    "value": 0.054166173263960934
                },
                {
                    "key": "i_EWl4f23vAlZ66okc_1",
                    "value": 0.03317604816154265
                }
            ],
            "queryId": "73605666-5d6c-4ea9-8fb0-fa4fecaab113",
            "category": "edge",
            "messageType": "QR_SIMILARITY"
        },
        {
            "content": [
                {
                    "key": "i_EWl4f23vAlZ66okc_1",
                    "value": 0.17281249923517789
                },
                {
                    "key": "i_9ZkTXIT2916JCrbU_1",
                    "value": 0.13694400922090108
                },
                {
                    "key": "i_3GB3sNdQd4w7WjcT_1",
                    "value": 0.1222841539577953
                },
                {
                    "key": "i_FY2grSrjXYT7JJcN_1",
                    "value": 0.036642984612959895
                },
                {
                    "key": "i_iG9qUCIPLRWr8zvY_1",
                    "value": 0.03524385982887068
                },
                {
                    "key": "i_ezec2nn4mynGHSes_1",
                    "value": 0.0347836695276918
                },
                {
                    "key": "i_A4sdAf4Wy89TQ84I_1",
                    "value": 0.031866054007638554
                },
                {
                    "key": "i_B4629NLw9Lgp5to6_1",
                    "value": 0.02360485080616064
                },
                {
                    "key": "i_xzlhDn9baGyQdmAn_1",
                    "value": 0.021909456403031897
                },
                {
                    "key": "i_dfPuM6Tvih4K7YDD_1",
                    "value": 0.021125449462932173
                }
            ],
            "queryId": "73605666-5d6c-4ea9-8fb0-fa4fecaab113",
            "category": "localcolor",
            "messageType": "QR_SIMILARITY"
        },
        {
            "content": [],
            "queryId": "73605666-5d6c-4ea9-8fb0-fa4fecaab113",
            "category": "quantized",
            "messageType": "QR_SIMILARITY"
        },
        {
            "content": [
                {
                    "key": "i_3GB3sNdQd4w7WjcT_1",
                    "value": 0.32704686459308396
                },
                {
                    "key": "i_9ZkTXIT2916JCrbU_1",
                    "value": 0.32147112192276067
                },
                {
                    "key": "i_EWl4f23vAlZ66okc_1",
                    "value": 0.2936238847020584
                },
                {
                    "key": "i_FmTdNWGCZwtF9efh_1",
                    "value": 0.25211769001039724
                },
                {
                    "key": "i_FY2grSrjXYT7JJcN_1",
                    "value": 0.014330035844392274
                }
            ],
            "queryId": "73605666-5d6c-4ea9-8fb0-fa4fecaab113",
            "category": "globalcolor",
            "messageType": "QR_SIMILARITY"
        }
    ]
}
```

## Response Description
* Response will be a JSON Object of model type SimilarityModel described below.
```
SimilarityModel : Object
{
  "categories": Array<String>,
  "results": Array<SimilarityQueryResult>
}

SimilarityQueryResult : Object
{
  "category": String,
  "content": Array<SegmentWeight>,
  "queryId": String,
  "messageType": "QR_SIMILARITY"
}

SegmentWeight : Object
{
  "key": String,
  "value": Float
}
```
* `categories` in `SimilarityModel` will contain all the categories queried.
* A `SimilarityQueryResult` is a result for a particular `category`. There will be as many `SimilarityQueryResult` as there are categories queried.
* `queryId` is same as what was in the request if specified or else randomly generated.
* `content` will be a JSON Array of `SegmentWeight` Objects.
* A `SegmentWeight` contains `segmentId` in `key` and its similarity matched value in `value`.