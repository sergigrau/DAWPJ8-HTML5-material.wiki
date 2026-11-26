# M16 - Notifications i Push

## Objectiu

Mostrar notificacions locals i conèixer el procés de subscripció a Push.

## Fitxers principals

* `M16_notifications_push.html`
* `js/M16_notifications_push.js`
* `M09_service-worker.js`

## Què fa

* Demana permís i mostra una notificació local amb el Service Worker.
* Permet crear una subscripció Push amb una clau pública VAPID o cancel·lar-la.
* El Service Worker gestiona els missatges `push` i els clics a les notificacions.

## Com provar-ho

Obre `M16_notifications_push.html` a `localhost` o HTTPS, prem **Demana permís** i després **Mostra una notificació local**. Per crear una subscripció, introdueix una clau pública VAPID vàlida.

Per enviar missatges Push reals cal un servidor amb la clau privada VAPID corresponent i les dades de la subscripció. Aquest exemple no inclou aquest servidor ni envia les dades de subscripció a cap servidor. Chromium DevTools permet simular un esdeveniment Push al Service Worker registrat.

## Conceptes clau

* `Notification.requestPermission()` i `showNotification()`
* `PushManager.subscribe()` i `PushSubscription.unsubscribe()`
* Esdeveniments `push` i `notificationclick`
* Context segur, permisos i compatibilitat del navegador
