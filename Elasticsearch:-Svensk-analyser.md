Elasticsearch använder "analyser" för att hantera text som bör indexeras. Vi kan använda analyser som "förstår" svenska för att göra det möjligt att sökning för t.ex. ordet "kvinna" hittar också "kvinnor".

I `createindex.js` i Sagenkarta-importer repositoriet skapar vi en ES index för sägendatabasen och konfigurerar vår nya index med följande settings:

```
{
  "analysis": {
    "filter": {
      **"swedish_stop"**: {
        "type":       "stop",
        "stopwords":  "_swedish_" 
      },
      "swedish_stemmer": {
        "type":       "stemmer",
        "language":   "swedish"
      }
    },
    "analyzer": {
      "swedish": {
        "tokenizer":  "standard",
        "filter": [
          "lowercase",
          "swedish_stop",
          "swedish_stemmer"
        ]
      }
    }
  }
}
```

Det som är viktigt här är `swedish_stop` och `swedish_stemmer`. Först tar analyseren alla "stopwords" (och, men, en, etc.) och sen kör den en "stemmer" för att "neutralisera" ord ("kvinnor" blir "kvinna" etc.).

När en index skapas, då måste man säga vilken analyser ska användas i "mappings":

```
{
    mappings: {
      legend: {
        properties: {
          year: {
            type: 'date'
          },
          title: {
            type: 'text',
            analyzer: 'swedish'
          },
          ...
        }
      }
    }
  }
}```
