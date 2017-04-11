Aggregate person id och namn:

```javascript
{
  "size": 0,
  "query": {
    "query_string": {
      "query": "text: personer",
      "analyze_wildcard": true
    }
  },
  "aggs": {
    "persons": {
      "nested": {
        "path": "persons"
      },
      "aggs": {
        "persons_id": {
          "terms": {
            "field": "persons.id",
            "size": 20,
            "order": {
              "_count": "desc"
            }
          },
          "aggs": {
            "persons_name": {
              "terms": {
                "field": "persons.name",
                "size": 20,
                "order": {
                  "_count": "desc"
                }
              }
            }
          }
        }
      }
    }
  }
}
```