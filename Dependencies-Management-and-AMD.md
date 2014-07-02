### Dependencies Management

#### Step 1. Predisponiamo il nostro ambiente
Portiamo il nostro ambiente di sviluppo ad una situazione stabile e funzionante.

`# git checkout websocket`

A questo punto possiamo cominciare ad utilizzare bower per fare da gestore di pacchetti, lanciando il seguente comando

`# bower init`

[img]

A questo punto abbiamo il nostro file `bower.json` con il seguente risultato:
```
{
  "name": "codemotion2014",
  "version": "0.0.1",
  "homepage": "https://github.com/marcocasario/codemotion2014",
  "authors": [
    "Luciano Murruni <luciano.murruni@gmail.com>"
  ],
  "description": "training",
  "main": "index.html",
  "moduleType": [
    "amd",
    "globals"
  ],
  "keywords": [
    "codemotion2014"
  ],
  "license": "MIT",
  "private": true,
  "ignore": [
    "**/.*",
    "node_modules",
    "bower_components",
    "test",
    "tests"
  ]
}
```

Aggiungiamo quindi i nostri moduli al progetto utilizzando questi comandi:
```
#bower install --save jquery
#bower install --save requirejs
```
[img]


Il comando --save specifica a bower che queste risorse devono essere inserite all'interno del file `bower.json`

Aprite il file `bower.json` e verificate che queste risorse sono effettivamente state inserite.

Per avere la lista completa dei pacchetti possibili da installare clicca qui http://bower.io/search/

> Un altro modo per installare una dipendenza attraverso bower è quella di inserirla manualmente nel file `bower.json`. Aggiungiamo tra le dipendenze anche bootstrap tra le dipendenze:
```
"dependencies": {
   "jquery": "~2.1.1",
   "requirejs": "~2.1.14",
   "bootstrap": "~3.2.0"
}
```
e lanciamo il comando
`# bower install`

### AMD