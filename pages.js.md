`/public/pages.js` används för att bygga sidorna som används i appen. Den använder sig av [class PageManager](PageManager.js) för skapa sidorna. `pm.addPage` accepterar följande argument:

| Argument | Returns | Beskrivning |
| --- | --- | --- |
| str id |  | Sidans ID. Måste vara unik. |
| bool private |  | Kräver inloggning för att se. |
| async function | | Kod att köra när sidan laddas. Inkludera alla REST requests här. `this` är sidans objekt, av typen Page (se nedan). |
| async function |  | Kod att köra när sidan laddats klart. `this` är sidans objekt, av typen Page (se nedan). |
| async function |  | Kod att köra när användaren navigerar från sidan. |
| str back |  | Ett ID till sidan tillbaka-knappen ska ta användaren. |
| async function |  | En funktion som körs när admin-data uppdateras. Används främst för att kommunicera med fysiska enheter. |

