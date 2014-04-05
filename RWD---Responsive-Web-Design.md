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

### Applichiamo le media query per smartphone

Stiamo usando l'approccio Mobile First (o Mobile Up) e partiamo quindi dalla risoluzione più bassa.La prima media query che vogliamo intercettare è quella che scatta dalla risoluzione più bassa alla risoluzione massima di 479px.

#### Step 1. Cominciamo inserendo alla fine del file style.css il blocco che mi permette di definire gli statement CSS per la media query:
```
/***** Media Queries *****/
/* Small screen */
@media only screen and (max-width: 479px) { 

}
```

Al suo interno cominciamo ad implementare le istruzioni per definire il comportamento dei componenti principali:

* container
* header
* main_section
* aside
* footer

#### Step 2. Specifichiamo al suo interno le seguenti proprietà

Una volta aggiunta la media query che scatterà non appena la risoluzione andrà sotto i 479px, posso comunicare cosa dovrà accadere.

Il layout a questa risoluzione deve svilupparsi verticalmente, con tutti gli elementi renderizzati uno sotto l'altro. Cominciamo nascondendo gli elementi come menù e banner che non devono essere visualizzati da uno device come lo smartphone applicando il "display:none;"

```
#header #nav ul { display: none; }
.banner_section { display: none; }
```

>Salva ed aggiorna la pagina
>http://localhost:8888

### Step 3. Definiamo per tutti i box principali la nuova dimensione ed i nuovi margini da usare:

```
.left { float: none; }
.right { float: none; }
#container { width: 320px; box-shadow: none; }
#header { width: 300px; height: 80px; padding: 0 10px; }
.main_section { width: 320px; float: none; padding: 20px 0; }
#aside { width: 300px; float: none; padding: 20px 10px; border-left: none; border-top: 1px solid #ccc; }
#footer { width: 300px; padding: 30px 10px; text-align: center; }
```

A questo punto basta sistemare i margini degli elementi che non si comportano correttamente per avere una pagina omogenea, visualizzata correttamente all'interno del nostro browser.