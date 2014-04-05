### Obiettivo del lab: lavorare con le informazioni sulla geolocalizzazione.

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

> facciamo ripartire il server!
>
> per fermare l'istanza precedente, premi 'CTRL+C'.


#### Step 2. Nuovi file del progetto

Aggiungiamo i nuovi file al progetto:

* company.html
* js/company.js

Aggiungiamo quindi il nuovo collegamento alla pagina company.html nel menù della nostra index.html.

```
<!-- @index.html -->
<li><a href="company.html" title="Company">Company</a></li>
```

Nella nuova pagina, che possiamo realizzare copiando il contenuto di index.html includiamo anche il caricamento della libreria js/company.js.

```
<!-- @company.html -->
<script src="js/main.js"></script>
<script src="js/company.js"></script>
```

#### Step 3. Lavoriamo con le HTML5 Geolocation API

Apriamo il file js/company.js, ed aggiungiamo una nuova funzione per la nostra pagina web.

```
/* Javascript @company.js */
/* Comincia la nostra applicazione */
function loadDemo() {

}
```

A questo punto controlliamo che il browser supporti le Geolocation API controllando se il nostro oggetto è valorizzato:
```
/* Javascript @company.js */
if(navigator.geolocation) {
}
```

Inseriamo all'interno del "if" il codice per caricare le informazioni sulla geolocalizzazione dell'utente che sta visitando la pagina utilizzando la funzione:

```
/* Javascript @company.js */
navigator.geolocation.getCurrentPosition(
   function(position) {
      //inserire il codice per aggiornare gli elementi della pagina
   },
   function(error){
      alert('error reported' + error);
   }, {
      enableHighAccuracy: true,
      timeout : 30000
   }
);
```


#### Step 4. Modifichiamo il DOM
A questo punto possiamo cambiare il dom del nostro file company.html per ospitare le informazioni che ci arrivano dall'oggetto geolocation.
 
All'interno della <section class="main_section"></section> lasciamo un solo <article>, rimuoviamo tutto il resto.

All'interno del nostro <article> aggiungiamo dei div specificando una classe/id per ognuno di questi attributi:
* accuracy
* altitude
* altitudeAccuracy
* heading
* latitude
* longitude
* speed

```
<!-- esempio di codice @company.html -->
<article class="article clearfix">
<div class="left">Accuracy: </div><div class="accuracy right">0</div><br>
<div class="left">Altitude: </div><div class="altitude right">0</div><br>
<div class="left">Altitude Accuracy: </div><div class="altitudeAccuracy right">0</div><br>
<div class="left">Heading: </div><div class="heading right">0</div><br>
<div class="left">Latitude: </div><div class="latitude right">0</div><br>
<div class="left">Longitude: </div><div class="longitude right">0</div><br>
<div class="left">Speed: </div><div class="speed right">0</div>
</article>
```

A questo punto all'interno della funzione javascript possiamo utilizzare jquery per popolare la nostra pagina web con le informazioni che ci arrivano dall'oggetto position.

```
/* @company.js */
$('.accuracy').html( position.coords.accuracy );
$('.altitude').html( position.coords.altitude );
$('.altitudeAccuracy').html( position.coords.altitudeAccuracy );
$('.heading').html( position.coords.heading );
$('.latitude').html( position.coords.latitude );
$('.longitude').html( position.coords.longitude );
```

> Quando sei pronto per fare il primo test, ricorda di aggiungere in fondo al tuo company.js il comando per inizializzare tutta la funzione appena creata.

 ```
/* Javascript @company.js */
/* Inizializzazione del codice */
loadDemo();
```

> Salva ed aggiorna la pagina http://localhost:8888

### Integriamo le Google API


#### Step 1. Includiamo le librerie





#### Step 2. Predisposizione dell'area per far ospitare la mappa





#### Step 3. Utilizzo delle librerie






> Salva ed aggiorna la pagina http://localhost:8888

#### Step 4. Aggiungiamo il percorso per raggiungere la sede





> Salva ed aggiorna la pagina http://localhost:8888
