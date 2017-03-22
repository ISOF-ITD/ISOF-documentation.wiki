Hämtar dokumenter av typ "tryckt" eller "arkiv". Hämtar också lista över socken id/namn relaterad till sökresultatet.
```json
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "type": "tryckt"
          }
        },
        {
          "match": {
            "type": "arkiv"
          }
        }
      ]
    }
  },
  "aggs": {
    "socken": {
      "nested": {
        "path": "places"
      },
      "aggs": {
        "id": {
          "terms": {
            "field": "places.id",
            "size": 100000
          },
          "aggs": {
            "name": {
              "terms": {
                "field": "places.name"
              }
            }
          }
        }
      }
    }
  }
}
```
Hämtar dokumenter som måste vara av typ "arkiv" eller "tryck" och var text måste innehålla orden "spöke" eller "häst".
```json
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "type": "tryckt"
          }
        },
        {
          "match": {
            "type": "arkiv"
          }
        }
      ],
      "must": [
        {
          "bool": {
            "should": [
              {
                "match": {
                  "text": "spöke"
                }
              },
              {
                "match": {
                  "text": "häst"
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```