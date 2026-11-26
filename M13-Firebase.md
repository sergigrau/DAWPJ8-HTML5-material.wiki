# M13 - Firebase Firestore

## Objectiu

Desar i consultar documents remots amb l'SDK modular de Firebase.

## Fitxers principals

* `M13_Firebase.html`
* `js/M13_firebase.js`

## Què fa

* Desa documents d'alumnes amb nom i nota a la col·lecció `usuaris`.
* Mostra els documents, esborra un document i filtra per notes superiors al valor introduït.
* Pot eliminar els documents de la col·lecció amb l'acció **neteja**.

## Com provar-ho

Configura un projecte Firebase amb Firestore i substitueix els valors de `firebaseConfig` a `js/M13_firebase.js` pels de l'aplicació web del projecte. Configura regles de seguretat apropiades, serveix la pàgina per HTTP(S) i obre `M13_Firebase.html`. Cal connexió per carregar l'SDK i accedir a Firestore.

Utilitza una col·lecció de prova: **neteja** elimina tots els documents accessibles de `usuaris`.

## Conceptes clau

* SDK modular: `initializeApp()`, `getFirestore()` i `collection()`
* `setDoc()`, `getDocs()`, `deleteDoc()` i `writeBatch()`
* Consultes amb `query()` i `where()`
