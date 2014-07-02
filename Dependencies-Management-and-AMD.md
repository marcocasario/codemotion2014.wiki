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


* Includere RequireJS all'interno della nostra index.hmtl 
`<script data-main="js/main" src="js/vendor/require.js"></script>` 
Sarà il nostro unico file javascript incluso nella index.html

* Creare un nuovo file `main.js` dentro la cartella `/js`, al suo interno inseriremo prima la configurazione di base relativa al nostro progetto e requirejs
```
var codemotion2014 = {
   model: {},
   view: {},
   controller: {},
   commonUtils: {},
   services: {},
   isProduction: true
};
var initialize = function() {};
requirejs.config({
   //By default load any module IDs from js/vendor
   baseUrl: 'js/',
   paths: {
      jquery: [
         'http://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min',
         //If the CDN location fails, load from this location
         'vendor/jquery-1.10.2.min'
      ],
      googlemap: 'https://maps.googleapis.com/maps/api/js?key=AIzaSyC3nvub6YdbJZLIKdNjcVDfh2vPbI60vus&sensor=false&callback=initialize',
      signals: 'vendor/signals'
   }
});
```

* Aggiungere quindi gli script per includere le librerie necessarie per far funzionare l'applicazione
```
requirejs(['vendor/modernizr-2.6.2.min'], function   ($) {
    //loaded and can be used here now.
    requirejs(['signals'], function   ($) {
        //loaded and can be used here now.
        requirejs(['jquery'], function   ($) {
            //jQuery, common and plugins
            //loaded and can be used here now.
            
//inserire qui le altre dipendenze

        });
    });
});
```