# Aggregations

Aggregate person id och namn:

```
{
  "size": 0,
  "query": {
    "query_string": {
      "query": "*",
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

Aggregate kön:
```
{
  "size": 0,
  "query": {
    "query_string": {
      "query": "*",
      "analyze_wildcard": true
    }
  },
  "aggs": {
    "persons": {
      "nested": {
        "path": "persons"
      },
      "aggs": {
        "gender": {
          "terms": {
            "field": "persons.gender",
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
```

Aggregate kategorier:
```
{
  "size": 0,
  "query": {
    "query_string": {
      "query": "text: spöke",
      "analyze_wildcard": true
    }
  },
  "aggs": {
    "category": {
      "terms": {
        "field": "taxonomy.category",
        "size": 20,
        "order": {
          "_count": "desc"
        }
      },
      "aggs": {
        "name": {
          "terms": {
            "field": "taxonomy.name",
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
```