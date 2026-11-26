# M11 - Server-Sent Events

## Objectiu

Rebre missatges enviats pel servidor a través d'una connexió SSE.

## Fitxers principals

* `M11_server_sent_events.html`
* `M11_servidorSSEPrimitiva.js`

## Què fa

* El servidor Node.js ofereix una pàgina i un punt d'accés `/events`.
* Cada connexió rep sis nombres diferents de l'1 al 49.
* El client mostra els nombres i tanca la connexió quan n'ha rebut sis.

## Com provar-ho

Des de l'arrel del repositori, inicia el servidor:

```sh
node M11_servidorSSEPrimitiva.js
```

Obre `http://localhost:8888/`. El port es pot canviar amb la variable d'entorn `PORT`. Un servidor estàtic no proporciona el punt d'accés SSE.

## Conceptes clau

* `EventSource` i esdeveniments `message`
* `text/event-stream`
* Comunicació unidireccional del servidor al navegador
