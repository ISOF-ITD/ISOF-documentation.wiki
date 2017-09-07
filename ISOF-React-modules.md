[Exempel sida](http://www4.sprakochfolkminnen.se/utveckling/reactjs/)

# AutocompleteInput

Den modulen fungerar som vanlig `<input />` men med stöd för autocomplete. Följande exempel fungerar som autocomplete fält för sockennamn från sägenkarta API.

```html
<AutocompleteInput 
	minChars="4" 
	valueField="name"
	searchUrl="http://www4.sprakochfolkminnen.se/sagner/api/locations/search/$s/search_field/place" 
	value={this.state.textInputValue} 
	onChange={this.textInputValueChangeHandler} />
```

## Import
```javascript
import AutocompleteInput from './../../ISOF-React-modules/components/views/AutocompleteInput';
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
		value={this.state.textInputValue} 
		onChange={this.textInputValueChangeHandler}
		listLabelFormatFunc={this.autocompleteFormatListLabel} />;
}
```

## Import LESS

Less/css för den modulen:
```less
@import "../ISOF-React-modules/less/ui-components/autocomplete-input.less";
```