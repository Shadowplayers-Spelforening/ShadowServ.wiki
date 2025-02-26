Sidan kan auto hantera speciella fält. Dessa uppdateras automatiskt när:

* En sida laddats (efter onLoad).
* En [Modal](Modal) skapats.

Vill du använda auto-bindings efter att du ändrat sidans DOM kan du använda this.autoBind().

Auto bindings som stöds:

* `[data-href]` : Skapar en länk till en sida i appen, och accepterar argument separerade med /. T.ex: `<a [data-href="storeEdit/1"]>Redigera produkt #1</a>`
