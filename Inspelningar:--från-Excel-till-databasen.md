Rutiner för att flytta Excel FileMaker export fil till databasen. Excel filen innehåller metadata om inspelningar för dialektkartan och referenser till ljudfiler.

Verktygen för den rutinen finns i [ISOF-data-tools](https://github.com/ISOF-ITD/ISOF-data-tools) repositorien.

1. Spara Excel filen till CSV, passa på att den sparas med utf-8.
2. `node csvToJson.js inut.csv output.json`
3. `node formatAudioJson.js output.json output_formated.json`
4. `node audioJsonGetSockenId.js output_formated.json`
5. `node audioDatabaseImport.js output_formated.json`