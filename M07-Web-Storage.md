# M07 - Web Storage

## Objectiu

Desar i recuperar parelles de nom i nota amb l'emmagatzematge del navegador.

## Fitxers principals

* `M07_webstorage.html`
* `js/M07_webstorage.js`

## Què fa

* Desa una nota associada a un nom i mostra els valors de `localStorage`.
* Permet esborrar una entrada pel nom o netejar l'emmagatzematge.
* Les dades persisteixen entre recàrregues del mateix origen.

## Com provar-ho

Obre `M07_webstorage.html`, desa un nom i una nota, i recarrega la pàgina. **Neteja** elimina tot el `localStorage` del mateix origen, incloses possibles dades d'altres pàgines.

## Conceptes clau

* `localStorage.setItem()`, `getItem()`, `removeItem()` i `clear()`
* Emmagatzematge de cadenes i origen web
