# M09 - Service Worker

## Objectiu

Registrar un Service Worker i observar com la Cache API ajuda a servir recursos sense connexió.

## Fitxers principals

* `M09_ServiceWorker.html`
* `M09_service-worker.js`

## Què fa

* Registra un Service Worker per a les pàgines del repositori dins del seu abast.
* Precarrega alguns recursos i desa altres respostes del mateix origen.
* Utilitza una pàgina alternativa per a navegacions que fallin sense connexió.
* El mateix worker també gestiona les notificacions Push de [M16](M16-Notifications-Push).

## Com provar-ho

Obre `M09_ServiceWorker.html` a `localhost` o HTTPS. Espera que el worker estigui activat, utilitza les eines del navegador per simular la desconnexió i prova els enllaços. El contingut extern i els recursos no emmagatzemats poden necessitar xarxa.

## Conceptes clau

* `navigator.serviceWorker.register()`
* Esdeveniments `install`, `activate` i `fetch`
* Cache API i estratègia de consulta de la memòria cau

AppCache és obsolet i no s'utilitza en aquest exemple.
