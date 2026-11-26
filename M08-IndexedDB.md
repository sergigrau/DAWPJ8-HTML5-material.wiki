# M08 - IndexedDB

## Objectiu

Gestionar dades estructurades de manera persistent amb IndexedDB.

## Fitxers principals

* `M08_indexedDB.html`
* `js/M08_indexedDB.js`

## Què fa

* Obre la base de dades `DAW2` i utilitza el magatzem `alumnes`.
* Desa o actualitza una nota per nom, mostra els registres i permet esborrar-ne un o tots.
* Mostra l'estat i els errors de les operacions.

## Com provar-ho

Obre `M08_indexedDB.html`, desa un alumne, recarrega la pàgina i comprova que continua a la taula. Prova **esborra** i **neteja**.

## Conceptes clau

* `indexedDB.open()` i `upgradeneeded`
* Magatzems d'objectes i clau `nom`
* Transaccions `readonly` i `readwrite`, `put()`, `getAll()` i `delete()`
