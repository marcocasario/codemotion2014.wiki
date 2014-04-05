### Installare ed usare il mediaBookmarklet
Il mediaQuery Bookmarklet è uno strumento utile in fase di progettazione e di test delle mediaqueries.


#### Step 1. Installare mediaQuery bookmarklet

> Il tool funziona su:
> * Chrome 9+
> * Safari 5.1.5
> * iOS 5.1.1

Aggiungere un nuovo bookmark con il seguente contenuto:
```
javascript:%20(function%20()%20{var%20jsCode%20=%20document.createElement(%27script%27);jsCode.setAttribute(%27src%27,%20%27http://sparkbox.github.com/mediaQueryBookmarklet/bookmarklet-js/mediaQueryBookmarklet.js%27);document.body.appendChild(jsCode);}());
```

![add bookmark](https://cloud.githubusercontent.com/assets/281553/2622245/18edecac-bc9b-11e3-9f1c-49d155338ace.png)

Oppure, [a questo indirizzo ](http://seesparkbox.com/foundry/media_query_bookmarklet) trovi la pagina ufficiale per installare il tool.

Una volta aggiunto sulla barra, per utilizzarlo sarà sufficiente cliccare sul link. Così facendo il tool verrà immediatamente eseguito.



#### Step 2. Usare il bookmarklet
Una volta lanciato il bookmarklet mostrerà una nuova "finestra" sul browser con le informazioni riguardo la dimensione in pixel della finestra del browser, la posizione del mouse in coordinate x e y, e il valore del min-width espresso in em.

![Bookmarklet in action](https://cloud.githubusercontent.com/assets/281553/2622250/a46eee74-bc9c-11e3-89eb-49f04c0fe1fd.png)

Cambiando la dimensione della finestra i valori nel box cambieranno di conseguenza. Questo tool ci permetterà, in fase di progettazione del sito, di capire a che risoluzioni applicare le mediaquery, ed in fase di test di vedere con precisione quando le mediaqueries verranno applicate



#### Step 3. Ulteriori tool per il responsive
Segue una lista di tool utili per lo sviluppo con le mediaquery:

[Viewport Resizer](http://lab.maltewassermann.com/viewport-resizer/)

[Crome Window Resizer](https://chrome.google.com/webstore/detail/window-resizer/kkelicaakdanhinjdeammmilcgefonfh)

[Resizer](http://codebomber.com/jquery/resizer/)


***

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