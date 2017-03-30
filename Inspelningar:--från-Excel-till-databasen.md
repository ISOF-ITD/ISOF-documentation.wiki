Rutiner för att flytta Excel FileMaker export fil till databasen. Excel filen innehåller metadata om inspelningar för dialektkartan och referenser till ljudfiler.

Verktygen för den rutinen finns i [ISOF-data-tools](https://github.com/ISOF-ITD/ISOF-data-tools) repositorien.

1. Spara Excel filen till CSV, passa på att den sparas med utf-8.
2. node csvToJson.js [csv fil] [json fil som vill skapas]
3. node formatAudioJson.js [den nya json filen] [formaterad json fil som vill skapas]
4. node audioJsonGetSockenId.js [den formaterade json filen]
5. node audioDatabaseImport.js [den formaterade json filen]