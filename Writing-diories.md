# Example requests & responses - POST, PUT & DELETE

[Create new request - POST /diories]()

[Create new response - POST /diories]()

[Update request - PUT /diories/1]()

[Update response PUT /diories/1]()

[Delete request - DELETE /diories/1]()

[Delete response - DELETE /diories/1]()



## Create new request - POST /diories

```
curl 'http://localhost:3000/v1//diories' \
  -H 'Content-Type: application/vnd.api+json' \
  -H 'Accept: application/vnd.api+json' \
  -H 'Authorization: 5e423f7c-8545-4ae9-ad7d-634a7f00e03a' \
  --data-binary '{
      "data": {
        "attributes": {
          "name": null,
          "diory-type": null,
          "date": null,
          "address": null,
          "background": null,
          "created": null,
          "modified": null
        },
        "type": "diories"
      }
    }'
```

## Create new response - POST /diories

```
{
   "data" : {
      "id" : "5674",
      "type" : "diories",
      "links" : {
         "self" : "http://localhost:3000/v1/diories/5674"
      },
      "attributes" : {
         "diory-type" : null,
         "diory-id" : "565221bd-d574-44b5-9ea4-addac10c620c",
         "version" : "0.1.9",
         "background" : null,
         "created" : "2017-01-06T10:16:15+02:00",
         "date" : null,
         "name" : null,
         "data" : {},
         "modified" : "2017-01-06T10:16:15+02:00",
         "room-id" : "5e423f7c-8545-4ae9-ad7d-634a7f00e03a",
         "address" : null,
         "location" : {
            "type" : "",
            "coordinates" : []
         }
      },
      "relationships" : {
         "room" : {
            "links" : {
               "self" : "http://localhost:3000/v1/diories/5674/relationships/room",
               "related" : "http://localhost:3000/v1/diories/5674/room"
            }
         },
         "connected-diories" : {
            "links" : {
               "self" : "http://localhost:3000/v1/diories/5674/relationships/connected-diories",
               "related" : "http://localhost:3000/v1/diories/5674/connected-diories"
            }
         },
         "connections" : {
            "links" : {
               "self" : "http://localhost:3000/v1/diories/5674/relationships/connections",
               "related" : "http://localhost:3000/v1/diories/5674/connections"
            }
         }
      }
   }
}
```