### Analisi della pagina per le risoluzioni Tablet

Come fatto per la sezione smartphone, analizziamo e progettiamo il comportamento della nostra pagina con una risoluzione più grande, decidiamo in che modo il contenuto deve disporsi all'interno della pagina.

#### Step.1 Apriamo la pagina
Portiamola alla risoluzione tablet (almeno 600px) restringendo la finestra del browser e leggendo i valori nel box del mediaQuery tool. 


Definiamo quindi i seguenti punti:
* cosa deve succedere al sito quando visualizzo la pagina con risoluzioni basse.
* qual'è il suo comportamento.
* come si deve disporre il contenuto.

#### Step.2 Applichiamo le media query per tablet
Sempre con un approccio Mobile First, la nostra seconda media query che vogliamo intercettare è quella che scatta ad una risoluzione tra 480px e 767px.

```
/* Tablet */
@media only screen and (min-width: 480px) and (max-width: 767px) {

}

```