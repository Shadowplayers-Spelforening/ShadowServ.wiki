Frontend använder följande mappstruktur:

* classes : JS-klasser
* classes_scanner : JS-klasser enbart för kiosklistan
* lib : Kodblibliotek
* media : Bilder etc

Följande filer finns i rootmappen

* index.html : Indexsidan.
* manifest.json : Manifest för webapp.
* [pages.js](pages.js) : Innehåller alla sidor man kan navigera till.
* scanner.html : Index för scannern (den på tablet i lokalen).
* serviceWorker.js : Serviceworker för webapp
* style_scanner.css : CSS för scannern.
* style.css : CSS för appen
* [templates.js](templates.js) : Templates för kod som delas mellan sidor. T.ex. att rita kioskprodukter eller användare.

# DbAsset.js

Frontend använder objekt som struktureras under `/public/classes` för att hantera diverse databasobjekt som returneras från REST-APIn. De flesta har `extends DbAsset` som gör det enklare att ladda data.

För att göra om ett JS objekt till ett databasobjekt kan du använda metoden `.load((obj)dataObj)`, anävnds ofta som första argument i `new`. DbAsset.

* `int id` : Databas id-nummer.
* `timestamp created`
* `timestamp updated`
* `function load((obj)data)` : Laddar data till ett objekt.
* `static function loadThese((arr)objects)` : Returnerar en array av generella objekt som asset objekt.
* `statis function loadThis((obj)data)` : Returnerar ett objekt.

# Rest

För att kommunicera med servern bör du använda en metod från sidohanteraren `pm` i `/public/pages.js`.

Ett exempel:

```
let data = await pm.restReq("GetAssets"); // Hämtar en array av spel
let assets = Inventory.loadThese(data); // Konverterar till `Inventory` objekt.
```

# Auto-hanterade objekt i PageManager

* `user` : Ett `User.js` objekt med den inloggade användaren. Använd `.exists()` för att se om en användare är inloggad.

# Notiser

Visar temporära notiser längst upp på sidan, t.ex felmeddelanden. I de flesta funktionerna är det bara att använda `throw new Error(meddelande)` för att auto-generera ett felmeddelande. I `pages.js` kan du enkelt skapa felmeddelanden och notiser via `pm.addError(text)` och `pm.addNotice(text)`.


