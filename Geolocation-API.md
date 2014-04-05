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


#### Step 3. Lavoriamo con le API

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

Successivamente modifichiamo il dom della pagina company.html per visualizzare queste infomazioni.


#### Step 4. Integriamo le Google API
