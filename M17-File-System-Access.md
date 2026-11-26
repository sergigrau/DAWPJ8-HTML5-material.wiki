# M17 - File System Access

## Objectiu

Obrir, editar i desar fitxers de text amb els selectors del sistema.

## Fitxers principals

* `M17_file_system_access.html`
* `js/M17_file_system_access.js`

## Què fa

* Obre un fitxer de text i en carrega el contingut en una àrea editable.
* Desa els canvis al fitxer o demana una ubicació amb **Desa com...**.
* Informa si la funcionalitat no és compatible o si una operació falla.

## Com provar-ho

Obre `M17_file_system_access.html` a `localhost` o HTTPS en un navegador compatible. Selecciona un fitxer de prova, edita'l i desa'l; també pots crear-ne un amb **Desa com...**.

## Conceptes clau

* `showOpenFilePicker()` i `showSaveFilePicker()`
* `FileSystemFileHandle.getFile()` i `createWritable()`
* Permisos, context segur i compatibilitat del navegador
