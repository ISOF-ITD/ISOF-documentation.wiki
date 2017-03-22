## Enkel query
Hämtar dokumenter som måste vara av typ "arkiv" eller "tryck" och var text måste innehålla orden "spöke" eller "häst".
<pre>
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            <b>"type": "tryckt"</b>
          }
        },
        {
          "match": {
            <b>"type": "arkiv"</b>
          }
        }
      ],
      "must": [
        {
          "bool": {
            "should": [
              {
                "match": {
                  <b>"text": "spöke"</b>
                }
              },
              {
                "match": {
                  <b>"text": "häst"</b>
                }
              }
            ]
          }
        }
      ]
    }
  }
}
</pre>
## Mer komplicerad query
Sägner av typ "tryckt" eller "arkiv" som är i category "E" och som har informant som föddes mellan 1880 och 1900.

Samtidigt hämtar ES alla socknar som tillhör sägner i den sökresultat (aggregering).
<pre>
GET sagenkarta/legend/_search
{
  "size": 10000,
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            <b>"type": "tryckt"</b>
          }
        },
        {
          "match": {
            <b>"type": "arkiv"</b>
          }
        }
      ],
      "must": [
        {
          "match": {
            <b>"taxonomy.category": "E"</b>
          }
        },
        {
          "nested": {
            "path": "persons",
            "query": {
              "bool": {
                "must": [
                  {
                    "range": {
                      <b>"persons.birth_year": {
                        "gte": 1880,
                        "lte": 1900
                      }</b>
                    }
                  },
                  {
                    "match": {
                      <b>"persons.relation": "informant"</b>
                    }
                  }
                ]
              }
            }
          }
        }
      ]
    }
  },
  <b>"aggs": {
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
  }</b>
}
</pre>