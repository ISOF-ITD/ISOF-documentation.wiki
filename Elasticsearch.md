```json
GET sagenkarta/legend/_search
{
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