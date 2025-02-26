Servermoduler använder en ORM (object relational model). Alla objekt som länkar till en databastabell är baserade på DB.js `extends DB`, vilket gör det enkelt att prata med databasen.

Fält som krävs:

* `static table` Namn på databastabell där datan hämtas från.
* `constructor` Måste köra super(...arguments), och this.load(...arguments) vilket auto-laddar data skickat till constructor. Constructor förväntar sig ett objekt med data som ska laddas in i objektet.


# DB.js

DB.js lägger automatiskt till följande parametrar:

| Parameter | Typ| Beskrivning |
| ------------- | ------------- | --------- |
| id | int | ID för objektet, relaterat till databastabellen. |
| created | date | Datum då objektet skapades. |
| updated | date | Datum då objektet uppdaterades. |


DB.js har följande funktioner:

| Funktion  | Argument | Beskrivning |
| ------------- | ------------- | ---- |
| constructor | | JS class constructor |
| load | (obj)data | Laddar automatiskt data från ett objekt till detta objekt. Typer som laddas måste matcha typerna i objektet. Med undantag för str som kan auto-konverteras från JSON till ett objekt |
| bool exists |  | Testar om objektet har ett positivt ID. |
| static async [obj/arr] get | (obj)fields, (var)limit | Hämtar data från databastabellen och returnerar automatiskt objekt av typen som du kör get på. Om limit är int hämtas max `limit` nummer objekt. Om limit är 1 returneras objektet direkt, annars en array med objekt. Om limit är 1 och inget objekt hittades returneras ett tomt objekt. Använd exist-funktionen för att testa. Om limit inte är 1 och inga objekt hittas returneras en tom array. Fields kan antingen vara ett nummer, varpå ett objekt hämtas via ID (limit sätts automatiskt till 1). Eller så kan limit vara ett objekt med fält som måste matcha raden i databasen. |
| async  delete |  | Tar bort objektet från databasen. |
| async dbQuery query | str query , array params = [], transaction = undefined | Kör en MYSQL query och returnerar ett node mysql objekt. Tranaction kan användas om du vill köra query i en transaction. Använd prepared statements med ? där params matchar ? |
| static async dbConnection getConnection |  | Försöker hämta en SQL anslutning från SQL poolen. |
| static async finalizeTransaction | (sqlTransaction)transaction | Avslutar en transaction. |
| static async rollbackTransaction | (sqlTransaction)transaction | Avbryter en transaction. |
| static async sqlTransaction getTransactionConnection | | Samma som dbConnection fast med transactions. |
| static async sqlQueryResult query | (str)query, (arr)params, (sqlTransaction)transaction | Samma som icke-statisk query. |
| static async begin | (str)user, (str)pass, (str)database, host="127.0.0.1" | Körs en gång när appen startas för att ansluta till databasen. Körs direkt på DB.js, inte en extension. |






