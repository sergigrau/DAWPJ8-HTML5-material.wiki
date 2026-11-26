# M14 - History API

## Objectiu

Gestionar la navegació i l'estat de la pàgina sense carregar una pàgina nova per a cada vista.

## Fitxers principals

* `M14_history.html`
* `js/M14_history.js`

## Què fa

* Afegeix o substitueix entrades de l'historial mitjançant els botons.
* Mostra el contingut i l'estat corresponents al paràmetre `pagina` de l'URL.
* Actualitza la vista en navegar enrere o endavant.

## Com provar-ho

Obre `M14_history.html`, prem **Pàgina 1**, **Pàgina 2** i **Replace URL**, i utilitza els controls enrere i endavant del navegador.

## Conceptes clau

* `history.pushState()`, `history.replaceState()` i `history.state`
* Esdeveniment `popstate`
* Paràmetres de cerca amb `URLSearchParams`
