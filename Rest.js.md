Detta är dokumentation för `/Rest.js`, inte `/public/classes/Rest.js`.

REST endpointen hanteras genom `index.js -> new ShadowServ() -> begin() -> Rest.js -> exec()` och ligger under `app.shadowplayers.nu/api` och accepterar enbart POST requests.

REST förväntar sig att POST ska vara ett JSON objekt med följande struktur:

```
{
  task : (str)taskName,
  args : (arr)arguments,
  token : (str)loginToken
}
```

För scannern accepterar den även fältet "scanner" och ska vara scannerns ID token (se databas-tabellen [Etc](Etc)).

* `task` : Ska ha samma namn som en funktion som börjar med antingen pvt/pub/adm/scan. Se nedan för namngivning.
* `args` : Argument som kan användas i funktionerna.
* `token` : En inloggingstoken. Skapas genom pubLogin.

# Namngivning:

För att skapa en ny task är det bara att skapa en ny funktion och ge funktionen ett av följande prefix:

* `pub` : Kan nås av alla, oavsett inloggning.
* `pvt` : Kan nås av alla inloggade medlemmar.
* `adm` : Kan enbart nås av inloggade administratörer.
* `scan` : Kan enbart nås av scannern (verifieras via scanner token).

Funktionen kan vara async. Du kan använda `throw new Error(message)` för att avbryta om du hittar fel, annars returnerar du helt enkelt data som ska skickas tillbaka till appen.

