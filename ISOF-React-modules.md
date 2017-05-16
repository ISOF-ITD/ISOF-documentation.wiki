# AutocompleteInput

Den modulen fungerar som vanligt `<input />` men med stöd för autocomplete. Följande exempel fungerar som autocomplete fält för sockennamn från sägenkarta API.

```html
<AutocompleteInput 
	minChars="4" 
	valueField="name"
	searchUrl="http://www4.sprakochfolkminnen.se/sagner/api/locations/search/$s/search_field/place" 
	value={this.state.textInput2Value} 
	onChange={this.textInput2ValueChangeHandler} />
```

## Parametrar
- minChar: minimum bokstäver som vi letar efter. Tidigare exempel t.ex. fungerar inte bra om vi letar bara efter en bokstav.
- valueField: vilket fält från enskilt JSON item skulle vi använda.
- searchUrl: url till api som hämtar autocomplete data. Lägg till "$s" var söktermen ska vara. T.ex.: www4.sprakochfolkminnen.se/sagner/api/locations/search/**$s**/search_field/place

I tidigare exempel tar vi in json som ser så ut, med valueField bestämmer vi att modulen skulle använda `name` fältet:
```json
{
  "data": [
    {
      "id": "133",
      "name": "Alfta sn",
      "lat": "61.348083",
      "lng": "16.100649",
      "c": "28"
    },
    {
      "id": "137",
      "name": "Bollnäs sn",
      "lat": "61.346153",
      "lng": "16.387079",
      "c": "2"
    }
  ]
}
```
- listLabelFormatFunc: function som kan användas som formater för varje punkt i listan.

Följande exempel visar första punkten så: "Alfta sn (61.348083, 16.100649)"
```javascript
autocompleteFormatListLabel(item) {
	return item.name+'('+item.lat+', '+item.lng+')';
}

render() {
	return <AutocompleteInput 
		minChars="4" 
		valueField="name"
		searchUrl="http://www4.sprakochfolkminnen.se/sagner/api/locations/search/$s/search_field/place" 
		value={this.state.textInput2Value} 
		onChange={this.textInput2ValueChangeHandler}
		listLabelFormatFunc={this.autocompleteFormatListLabel} />;
}
```