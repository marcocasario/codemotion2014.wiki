### Installare ed usare il mediaBookmarklet
Il mediaQuery Bookmarklet è uno strumento utile in fase di progettazione e di test delle mediaqueries.

#### Step 1. Installare mediaQuery bookmarklet
Scaricare il file dal seguente indirizzo: http://seesparkbox.com/foundry/media_query_bookmarklet.Per installarlo è sufficiente trascinarlo sulla barra dei proferiti del browser.
![lab1_1](https://cloud.githubusercontent.com/assets/281553/2592949/d8f7a826-ba7a-11e3-9666-2d8e70af6fb9.png)

Una volta aggiunto sulla barra, per utilizzarlo sarà sufficiente cliccare sul link. Così facendo il tool verrà immediatamente eseguito.

#### Step 2. Usare il bookmarklet
Una volta lanciato il bookmarklet esporrà una finestra in alto a sinistra Comparirà un box inalto a sinistra con le informazioni riguardo la dimensione in pixel della finestra del browser, la posizione del mouse in coordinate x e y, e il valore del min-width espresso in em.

[image]

Cambiando la dimensione della finestra i valori nel box cambieranno di conseguenza. Questo tool ci permetterà, in fase di progettazione del sito, di capire a che risoluzioni applicare le mediaquery, ed in fase di test di vedere con precisione quando le mediaqueries verranno applicate

#### Step 3. Ulteriori tool per il responsive
Segue una lista di tool utili per lo sviluppo con le mediaquery:

RWD Bookmarklet
Resize Window
Resolution Test

### Analisi della pagina alle basse risoluzioni
L'approccio mobile first (o mobile up) è quello che parte dalla progettazione della pagina alle basse risoluzioni per vedere come si comporta il contenuto.

#### Step 1. Posizionarsi sul ramo responsive-dev
```
# git checkout responsive-dev
```

#### Step 2. Aprire la pagina
Aprire nel browser all'indirizzo: http://localhost:8888 
> la porta se specificata all'avvio del server.js potrebbe essere diversa

Aprire il codice sorgente e studiare velocemente la struttura semantica della pagina. 
Analizzare come la pagina si comporta all'interno del browser.

#### Step 3. Lanciare il mediaQuery bookmarklet

Lanciare il bookmarklet. Comparirà un box in alto a sinistra con le informazioni riguardo la dimensione in pixel della finestra del browser, la posizione del mouse in coordinate x e y, e il valore del min-width espresso in em.

#### Step 4. Studiare il comportamento alle basse risoluzioni

Portarsi alla risoluzione più bassa (almeno 400px) restringendo la finestra del browser e leggendo i valori nel box del mediaQuery tool.

Definire quindi i seguenti punti
* cosa succede al sito quando visualizzo la pagina con risoluzioni basse.
* qual'è il suo comportamento.
* come si deve disporre il contenuto.

#### Step 5. Implementiamo il comportamento desiderato del contenuto alle basse risoluzioni

Si comincia con la progettazione della prima media query, quella che definirà come il cotnenuto dovrà disporsi nella viewport del browser.
