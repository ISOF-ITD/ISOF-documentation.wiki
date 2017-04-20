## Enkel query
Hämtar dokumenter som måste vara av typ "arkiv" eller "tryck" och var text måste innehålla orden "spöke" eller "häst".
<pre>
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "must": [
        {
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
</pre>
## Kombinerad query och aggregering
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

## Geo query

Hämtar dokumenter var places.location faller inom specifik område (57.91, 12.70; 57.74, 12.90).

Samtidigt hämtar alla socknar som tillhör sägner i den sökresultat (aggregering).

<pre>
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "must": {
        "nested": {
          "path": "places",
          "query": {
            "bool": {
              "filter": {
                <b>"geo_bounding_box": {
                  "places.location": {
                    "top_left": {
                      "lat": 57.910060,
                      "lon": 12.701569
                    },
                    "bottom_right": {
                      "lat": 57.741869,
                      "lon": 12.902069
                    }
                  }
                }</b>
              }
            }
          }
        }
      }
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
</pre>

## Topic modeling data

Aggregate topics. `reverse_nested` gör att vi hämtar antal documenter/sägner som har detta term.

<pre>
{
  "query": {
    "query_string": {
      "query": "taxonomy.category: A"
    }
  },
  "size": 0,
  "aggs": {
    "category": {
      "terms": {
        "field": "taxonomy.name"
      }
    },
    "topics": {
      "nested": {
        "path": "topics"
      },
      "aggs": {
        "topic_terms": {
          "nested": {
            "path": "topics.terms"
          },
          "aggs": {
            "topic_term": {
              "terms": {
                "field": "topics.terms.term",
                "size": 10
              },
              "aggs": {
                "parent_doc_count": {
                  "reverse_nested": {}
                }
              }
            }
          }
        }
      }
    }
  }
}
</pre>

## more_like_this

Hämtar dokumenter med text som liknar angiven text.
<pre>
GET sagenkarta/legend/_search
{
  "query": {
    <b>"mlt"</b>: {
      "fields": [
        "text"
      ],
      "like": "Vid tvättning av lik skulle linnetrasorna varmed liket torkades förvaras i ladugården innanför dörren under taket på någon takås för att användas vid tillkommande behov. Fick man utslag som finnar och bölder skulle man tvätta med trasorna och då bli botad.",
      "min_term_freq": 1,
      <b>"max_doc_freq"</b>: 200
    }
  }  
}
</pre>

## Anpassad scoring värde

När vi söker på ord i topic modeling data då kan vi anpassa scoring värdet som sorterar resultatet till ett speciellt värde i databasen. Här använder vi "probability" värdet som kommer från topic modelling data. Vi letar efter ordet "varg" och får först dom documenter var "varg" har högsta "propability" siffran.

<pre>
GET sagenkarta/legend/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "nested": {
            "path": "topics",
            "query": {
              "bool": {
                "should": [
                  {
                    "nested": {
                      "path": "topics.terms",
                      "query": {
                        "bool": {
                          "should": [
                            {
                              <b>"function_score"</b>: {
                                "query": {
                                  "match": {
                                    <b>"topics.terms.term": "varg"</b>
                                  }
                                },
                                <b>"functions": [
                                  {
                                    "field_value_factor": {
                                      "field": "topics.terms.probability"
                                    }
                                  }
                                ]</b>
                              }
                            }
                          ]
                        }
                      }
                    }
                  }
                ]
              }
            }
          }
        }
      ]
    }
  }
}
</pre>
