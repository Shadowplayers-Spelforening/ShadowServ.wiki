Modal kan användas från en sida via `this.setModal( (arr)divs, (bool)padding=true, (bool)overflow=false, (fn)onClose=null )` och skapar en en modal (popup-ruta).

## Argument:

* `(arr)divs` : En array av DOM element att visa.
* `(bool)padding` : Om den sätts till false tas padding bort från modal-rutan.
* `(bool)overflow` : Om den sätts till false döljs overflow, annars används scroll.
* `(fn)onClose` : Funktion som körs när rutan stängs. `this` är PageManager objektet som används för sidohantering.
