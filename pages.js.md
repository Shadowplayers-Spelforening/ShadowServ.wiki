`/public/pages.js` används för att bygga sidorna som används i appen via `pm.addPage`. Den använder sig av `class PageManager` för skapa sidorna. `pm.addPage` accepterar följande argument:

| Argument | Returns | Beskrivning |
| --- | --- | --- |
| str id |  | Sidans ID. Måste vara unik. |
| bool private |  | Kräver inloggning för att se. |
| async function(...arguments) | | Kod att köra när sidan laddas. Inkludera alla REST requests här. `this` är sidans objekt, av typen Page (se nedan). |
| async function(...arguments) |  | Kod att köra när sidan laddats klart. `this` är sidans objekt, av typen Page (se nedan). |
| async function |  | Kod att köra när användaren navigerar från sidan. |
| str back |  | Ett ID till sidan tillbaka-knappen ska ta användaren. |
| async function |  | En funktion som körs när admin-data uppdateras. Används främst för att kommunicera med fysiska enheter. |

# HTML Kod

Sidors HTML kod skrivs i index.html, men kan ändras via kod. Sidorna använder `id="page_<sidansNamn>"` och `class="page hidden"`.

# class Page

Alla funktioner i addPage har `this` som ett Page objekt. Page har följande parametrar och funktioner:

* `PageManager parent` : Pekar mot PageManager som hanterar alla sidor.
* `bool firstLoad` : Används i onLoad, om den är true har sidan laddats tidigare.
* `str id` : Sidans ID.
* `bool private` : True om sidan enbart kan ses om man är inloggad. Lita inte på detta i backend!
* `Map data` : Använd detta för att sätta custom data på objektet.
* `str back` : Om sidan ska ha tillbaka-knappen, och vilken sida den ska gå till.
* `async function onLoad/onBuild/onUnload` : Se ovan.
* `autoBind` : Uppdaterar [auto-bindings](Auto_Bindings).
* `function setBack((str)back)` : Uppdaterar tillbaka-knappen.
* `static make( str type = "div", str text = "", arr classList = [], DOMElement parent = false)` : Skapar ett DOM element av typen type och sätter innerText till text. Den lägger även till classList i elementets class list. Om parent inte är false lägger den till elementet i parent via `parent.append()`.
* `function getDom` : Returnerar DOM elementet för sidan. Används för att ändra information på sidan.
