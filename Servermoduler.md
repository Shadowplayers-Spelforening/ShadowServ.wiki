Servermoduler använder en ORM (object relational model). Alla objekt som länkar till en databastabell är baserade på DB.js `extends DB`, vilket gör det enkelt att prata med databasen.

Fält som krävs:

* `static table` Namn på databastabell där datan hämtas från.
* `constructor` Måste köra super(...arguments), och this.load(...arguments) vilket auto-laddar data skickat till constructor. Constructor förväntar sig ett objekt med data som ska laddas in i objektet.


# DB.js

DB.js har följande funktioner:

