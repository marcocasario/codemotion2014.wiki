### Obiettivo del lab: lavorare con tutte le informazioni sulla geolocalizzazione.

#### Step 1. Cambiamo la release di sviluppo

Il passaggio successivo prevede il cambio del ramo in cui stiamo lavorando.
Git tiene traccia di tutte le modifiche fatte, quindi per cambiare ramo dobbiamo prima annullare tutte le modifiche fatte sui file che abbiamo modificato con il comando:

```
# !bash
# git checkout *
```

A questo punto possiamo aggiornare il nostro progetto con il nuovo step
```
# !bash
# git checkout responsive
```

> facciamo ripartire il server
> per fermare l'istanza precedente, possiamo premere la combinazione di tasti 'CTRL+C' direttamente all'interno della shell in cui.

#### Step 2. Nuovi file del progetto

Aggiungiamo i nuovi file al progetto:

* company.html
* js/company.js

Aggiungiamo quindi il link al nuovo file direttamente nel menù del nostro file index.html.
Nella nostra nuova pagina, che possiamo realizzare copiando index.html in company.html includiamo il caricamento della libreria js/company.js.


#### Step 3. Lavoriamo con le HTML5 Geolocation API

Apriamo il file js/company.js, ed aggiungiamo una nuova funzione che inizializza l'applicazione.
```
#! Javascript
/* Comincia la nostra applicazione */
function loadDemo() {

}
```

A questo punto controlliamo che il browser supporti le Geolocation API controllando se il nostro oggetto è valorizzato:
```
#!Javascript
if(navigator.geolocation) {
}
```

Inseriamo all'interno del controllo il codice per caricare le informazioni sulla geolocalizzazione dell'utente che sta visitando la pagina.

#### Step 4. Modifichiamo il DOM
A questo punto possiamo cambiare il dom del nostro file company.html per ospitare le informazioni che ci arrivano dall'oggetto geolocation.
 
All'interno della <section class="main_section"></section> lasciamo un solo article e rimuoviamo tutto il resto.

All'interno del nostro article aggiungiamo dei div specificando una classe per ognuno di questi attributi:
* accuracy
* altitude
* altitudeAccuracy
* heading
* latitude
* longitude
* speed


> Ricorda di inizializzare la funzione loadDemo() al document.ready per vedere il risultato in pagina.

#### Step 4. Integriamo le Google API
