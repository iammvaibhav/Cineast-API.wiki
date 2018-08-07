## POST /api/v1/find/segments/similar
Find all the similar segments for the similarity query provided in the request body.

## Request Description
* This request expects a JSON Object of type [`SimilarityQuery`](Objects-Glossary#similarityquery) in body which contains the details about query.

## Example Request using cURL
```
curl -X POST http://localhost:4567/api/v1/find/segments/similar \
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
```json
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
* Response will be a JSON Object of type [`SimilarityResult`](Objects-Glossary#similarityresult) containing results.