# M05 - Geolocalització

## Objectiu

Obtenir la ubicació de l'usuari i mostrar-la en un mapa.

## Fitxers principals

* `M05_geolocalitzacio.html`
* `js/M05_geolocalitzacio_OpenStreetMaps.js`

## Què fa

* Inicialitza un mapa OpenLayers amb cartografia d'OpenStreetMap.
* Demana la posició actual i centra el mapa amb un marcador.
* Mostra un missatge si no es pot obtenir la ubicació.

## Com provar-ho

Obre `M05_geolocalitzacio.html` a `localhost` o HTTPS i concedeix el permís de localització. Les biblioteques i el mapa requereixen connexió.

## Conceptes clau

* `navigator.geolocation.getCurrentPosition()`
* Permisos i context segur
* Coordenades i projeccions amb OpenLayers

El fitxer `js/M05_geolocalitzacio_GoogleMaps.js` és una alternativa que necessita carregar Google Maps JavaScript API amb una clau vàlida; la pàgina està configurada per utilitzar OpenLayers.
