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

```
<!-- @index.html/company.html -->
<li><a href="contact.html" title="contact">Contact</a></li>
```

Nella nuova pagina, che possiamo realizzare copiando il contenuto di index.html includiamo anche il caricamento della libreria js/contact.js.

```
<!-- @contact.html -->
<script src="js/main.js"></script>
<script src="js/contact.js"></script>
```


#### Step 2. Utilizziamo le HTML5 Webstorage API

La nostra pagina dei contatti deve contenere nella parte centrale solo il form per l'inserimento dei dati anagrafici.
Aggiungiamo se non è presente in pagina il form:
```
<form id="form" class="form_box">
                    <fieldset class="fieldset">
                        <ol>
                            <li class="left">
                                <label class="label" for="firstname">Name *</label><br>
                                <input class="input" id="firstname" name="firstname" type="text" placeholder="First and last name" required autofocus>
                            </li>
                            <li class="right">
                                <label class="label" for="email">Email *</label><br>
                                <input class="input" id="email" name="email" type="email" placeholder="example@domain.com" required>
                            </li>
                        </ol>
                    </fieldset>
                    <fieldset class="fieldset">
                        <ol>
                            <li class="left">
                                <label class="label" for="born">Date of birth *</label><br>
                                <input class="input" id="born" name="born" type="date" min="1959-01-01" max="2010-01-01" required>
                            </li>
                            <li class="right">
                                <label class="label" for="topic">Topic *</label><br>
                                <input class="input" id="topic" name="topic" type="text" list="topic_list" required>
                                <datalist id="topic_list">
                                    <option>help</option>
                                    <option>job</option>
                                    <option>info</option>
                                    <option>thanks</option>
                                </datalist>
                            </li>
                        </ol>
                    </fieldset>
                    <fieldset class="fieldset">
                        <ol>
                            <li class="left">
                                <label class="label" for="note">Note *</label><br>
                                <textarea class="textarea" id="note" name="note" rows="5" required></textarea>
                            </li>
                        </ol>
                    </fieldset>

                    <fieldset class="fieldset">
                        <button class="submit" type=submit>Send</button>
                    </fieldset>
                </form>
```

Rimuoviamo tutto il resto degli oggetti superflui presenti nella "main_section".


Aggiungiamo nel nostro file contact.js l'evento al submit del form.
```
$('#form').submit(saveUser);
```

Implementiamo quindi la nuova funzione saveUser:
```
function saveUser (e){
    e.preventDefault();
    //se i dati vengono popolati con successo, inviamo la richiesta al servizio
    if ( userModel.setData($(this).serializeArray())){
        saveLocalstorageData();
    }
}
```

La funzione saveUser, richiamata al click sul tasto send, richiama la funzione saveUser() che richiama due funzioni:

userModel.setData();
saveLocalStorageData();

> e.preventDefault() serve solo per bloccare le azioni di default della pagina. in alcuni casi (IE < 9) potrebbe essere necessario anche un return false;

Implementiamo le due funzioni richieste dalla funzione saveUser();

#### userModel()
```
function UserModel(  ) {
    if ( !isNotNull( data )){
      var data = {};
    }

    //set data model
    this.setData = function ( newData ){
        
        if (newData && newData.length > 0){
            for (var i = 0; i < newData.length; i++){
                data[newData[i].name] = newData[i].value;
            }
        }else if ( isNotNull( newData ) ){
            data = newData;
        }else {
            console.log('Errore....');
            return false;
        }
        return true;

    };

    //get data model
    this.getData = function (){
        return data;
    };
    return this;
}
```

#### saveLocalstorageData( )
```
function saveLocalstorageData( ){
    console.log('Salvataggio dei dati utente', userModel);
    //
    localStorage.setItem('userData', JSON.stringify( userModel.getData()) )
    return true;

}
```

Aggiungiamo anche la funzione


***
### Communication API
#### Step 1. 



***
### Networking API
#### Step 1. 
