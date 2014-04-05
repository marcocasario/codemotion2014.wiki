### Webstorage API - Communication API - Networking API
Obiettivo del lab: 
Storicizzare dati all'interno del browser utilizzando l'oggetto localstorage
Caricamento di un'immagine rascinandola all'interno della pagina web nell'area predisposta
Controlliamo lo stato della connessione per prevenire eventuali perdite di dati

#### Step 1. Cambiamo la release di sviluppo
Il passaggio successivo potrebbe prevedere il cambio del ramo in cui stiamo lavorando.
Se decidiamo di farlo dobbiamo prima di tutto annullare tutte le modifiche fatte sui file che abbiamo modificato con il comando:
```
# git checkout [nomefile]
```

> Se vuoi mantenere le modifiche che hai fatto, puoi sempre clonare il progetto in una nuova cartella!

A questo punto possiamo aggiornare il nostro progetto con il nuovo step
```
# git checkout geolocation
```

> facciamo ripartire il server!
>
> per fermare l'istanza precedente, premi 'CTRL+C'.


***

### Webstorage API
#### Step 1. Nuovi file del progetto
js/contact.js
contact.html

Aggiungiamo quindi il nuovo collegamento alla pagina contact.html nel menù della nostra index.html e del nostro file company.html.

<!-- @index.html/company.html -->
<li><a href="contact.html" title="contact">Contact</a></li>

Nella nuova pagina, che possiamo realizzare copiando il contenuto di index.html includiamo anche il caricamento della libreria js/contact.js.

<!-- @contact.html -->
<script src="js/main.js"></script>
<script src="js/contact.js"></script>


#### Step 2. Comincia le HTML5 Webstorage API





***
### Communication API
#### Step 1. 



***
### Networking API
#### Step 1. 

