# DAWPJ8 - Material HTML5

Benvingut/da a la wiki del projecte **DAWPJ8-HTML5-material**. Aquesta wiki descriu els exercicis del repositori i les APIs que s'hi treballen.

## Taula de continguts

| Mòdul | Títol | Conceptes clau |
| --- | --- | --- |
| [M01](M01-Semantic) | HTML semàntic | `header`, `nav`, `main`, `article` |
| [M02](M02-Canvas) | Canvas | dibuix 2D, textures, animació |
| [M03](M03-Audio) | Àudio | `audio`, reproducció, temps |
| [M04](M04-Video) | Vídeo | `video`, controls, miniatures |
| [M05](M05-Geolocalitzacio) | Geolocalització | `navigator.geolocation`, OpenLayers, OpenStreetMap |
| [M06](M06-Drag-and-Drop) | Drag and Drop | arrossegar, `DataTransfer`, tauler |
| [M07](M07-Web-Storage) | Web Storage | `localStorage`, clau i valor |
| [M08](M08-IndexedDB) | IndexedDB | magatzem, transaccions, persistència |
| [M09](M09-Service-Worker) | Service Worker | registre, Cache API, funcionament sense connexió |
| [M10](M10-Web-Workers) | Web Workers | processament en segon pla, missatges |
| [M11](M11-Server-Sent-Events) | Server-Sent Events | `EventSource`, servidor Node.js |
| [M12](M12-Moduls) | Mòduls ES | `import`, `export`, Canvas |
| [M13](M13-Firebase) | Firebase Firestore | documents, consultes, SDK modular |
| [M14](M14-History) | History API | `pushState`, `replaceState`, `popstate` |
| [M15](M15-File-API) | File API | selecció, lectura, previsualització |
| [M16](M16-Notifications-Push) | Notifications i Push | permisos, subscripció, Service Worker |
| [M17](M17-File-System-Access) | File System Access | obertura, edició, desament |
| [M18](M18-Web-Audio) | Web Audio | oscil·lador, volum, visualització |

## Execució

Des de l'arrel del repositori, inicia un servidor local:

```sh
python3 -m http.server 8000
```

Obre `http://localhost:8000/` i selecciona el fitxer HTML de l'exercici. Els mòduls ES i els workers s'han de servir per HTTP(S). La geolocalització, els Service Workers, Notifications, Push i File System Access requereixen un context segur, com HTTPS o `localhost`. Algunes APIs també depenen del navegador i dels permisos de l'usuari.

L'exercici [M11](M11-Server-Sent-Events) necessita el seu propi servidor Node.js. Els exercicis [M13](M13-Firebase) i [M16](M16-Notifications-Push) tenen requisits addicionals de configuració.

## Tecnologies

* HTML, CSS i JavaScript
* APIs web del navegador
* Node.js per al servidor SSE
* OpenLayers, OpenStreetMap i Firebase Firestore
