### Componenti necessari
Di seguito sono elencati tutti i software necessari per procedere con i LAB

#### Installare Node JS
scaricare ed installare l'ultima versione di nodejs dal sito http://nodejs.org/


#### Installare Yeoman
Installato nodejs avremo a disposizione la gestione dei pacchetti direttamente da nodejs con il comando
> For npm versions < 1.2.10.
> Il parametro -g installa il pacchetto a livello globale
```
# npm install -g yo
```

#### Bower & Grunt
```
# npm install -g grunt-cli bower
```


#### Installare il generatore di template HTML5 Boilerplate
```
# npm install -g generator-h5bp
```

#### Inizializzare il progetto
Ora siamo tutti gli strumenti necessari per inizializzare il progetto con il comando:

Creiamo una nuova cartella "codemotion"
```
# mkdir codemotion
```

Spostiamoci al suo interno e lanciamo il comando:
```
# yo h5bp
```

![h5bp](https://cloud.githubusercontent.com/assets/281553/2622276/d299a322-bc9f-11e3-91a7-439edc7a45af.png)

Il comando appena eseguito crea un progetto vuoto con tutte le risorse necessarie.

***
### Inizializzare il progetto Codemotion2014

Utilizzeremo alcuni comandi di git per clonare il progetto e spostarci all'interno delle release.

Cominciamo facendo un clone dell'itero progetto, dalla cartella codemotion lanciamo il comando:
```
git clone https://github.com/marcocasario/codemotion2014.git
```

![clone](https://cloud.githubusercontent.com/assets/281553/2622290/0f816976-bca2-11e3-8a97-ea0ee7a8d701.png)