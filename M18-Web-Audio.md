# M18 - Web Audio

## Objectiu

Generar, controlar i visualitzar un senyal d'àudio amb Web Audio API.

## Fitxers principals

* `M18_webaudio.html`
* `js/M18_webaudio.js`

## Què fa

* Crea un oscil·lador i el connecta a un node de guany, un analitzador i la sortida d'àudio.
* Permet modificar la freqüència, la forma d'ona i el volum.
* Dibuixa el senyal en un Canvas i permet iniciar i aturar el so.

## Com provar-ho

Obre `M18_webaudio.html`, comprova el volum i prem **Inicia el so**. Modifica els controls mentre sona i prem **Atura el so**. L'inici requereix una acció de l'usuari.

## Conceptes clau

* `AudioContext`, `OscillatorNode`, `GainNode` i `AnalyserNode`
* Freqüència, formes d'ona i guany
* `getByteTimeDomainData()` i `requestAnimationFrame()`
