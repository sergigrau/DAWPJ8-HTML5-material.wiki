# M10 - Web Workers

## Objectiu

Executar processament d'imatges en fils de treball separats del fil principal.

## Fitxers principals

* `M10_webworkers.html`
* `js/M10_webworkers.js`, `js/M10_worker.js` i `js/M10_worker_logica.js`
* `imatges/html5.jpeg`

## Què fa

* Carrega una imatge en un Canvas i la divideix entre diversos workers.
* Envia dades de píxels als workers perquè hi apliquin un efecte de desenfocament.
* Mostra el resultat i missatges d'estat; permet aturar el processament.

## Com provar-ho

Obre `M10_webworkers.html` des d'un servidor HTTP, tria el nombre de workers i prem **Efecte**. Pots prémer **atura Workers** mentre s'executen.

## Conceptes clau

* `Worker`, `postMessage()` i esdeveniments `message`
* `ImageData` i Canvas
* `terminate()` i processament en segon pla
