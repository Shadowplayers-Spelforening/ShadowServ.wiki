Dokumentation för kod. ShadowServ använder nodejs och mariadb.

För att installera:

1. Klona foldern.
2. Kör npm install.
3. Redigera [config.js](config.js)
4. Kör via `node index`

Projektet använder enbart rå javascript, inga ramverk krävs.

Följande mappstruktur används

* modules : [Servermoduler](Servermoduler)
* public : [Frontend filer](Frontend+Filer)


Med följande filer i root directory:

* config.js : Projektkonfiguration. Laddas ej upp på github.
* index.js : Startpunkt för projektet. Körs via `node index`
* LICENSE : Licens för koden.
* package.json/package-lock.json : NodeJS filer som konfigurerar projektet.
* README.md : Readme för github.
* [Rest.js](Rest.js) : Hanterar REST requests.
* todo.txt : Att-göra-lista
* unit_tests.js : Används för att testa kod.

Generellt består appen av `public/pages.js` som kommunicerar med servern via `/Rest.js`
