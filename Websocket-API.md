### Websocket API
In questa esercitazione vedremo come utilizzare le connessioni Websocket di HTML5 realizzando una chat.


#### Step 1. Predisposizione
```
# git checkout webstorage-dev
```

> facciamo partire il server!
>
> per fermare l'istanza precedente, premi 'CTRL+C'.



#### Step 2. Il modulo nodejs-websocket
La versione del server realizzato in node js, in questo esercizio deve essere modificata.
La prima versione rispondeva alla porta indicata oppure alla porta 8888.
In questo caso dobbiamo creare una nuova porta, che ci consenta di aprire una connessione websocket con il client che apre la pagina web.

####  Installiamo il nuovo modulo

Per poter funzionare, il server websocket ha bisogno di un nuovo modulo, che non è installato di default da node.js.
Direttamente da command line, installiamolo utilizzando il gestore di pacchetti npm di nodejs:
```
# npm install nodejs-websocket
```

Per verificare che tutto sia andato a buon fine, all'interno del nostro progetto è stata creata una nuova cartella node_modules. Al suo interno è stata creata un'altra cartella nodejs-websocket.

**[screenshot]**

#### Step 3. Il codice HTML

Creiamo una nuova area dove saranno visualizzati i messaggi, sostituiamo l'attuale 

```
<section class="banner_section"></section>
```

con il seguente codice:
```
<section id="support_section" class="support_section text_style">
    <div class="welcome_message_area">Benvenuto, il supporto tecnico ti fornirà le informazioni necessarie per ogni tua esigenza.</div>
    <div class="title_message_area hide">Dashboard</div>
    <ul class="message_area"></ul>
</section>
```


All'interno del nostro <article> inseriremo invece le informazioni necessarie per dare la possibilità all'utente di scegliere un nickname e una volta effettuato il "login" di inviare un nuovo messaggio.

Ecco il codice per fare il login:
```
<article class="article clearfix nickname_area">
<form id="form_nickname" class="form_box">
    <fieldset class="fieldset">
        <ol>
            <li class="left">
                <label class="label" for="nickname">Nickname *</label><br>
                <input class="input" id="nickname" name="nickname" type="text" placeholder="Inserisci il tuo nickname" required autofocus>
            </li>
            <li><br><button class="submit" type=submit>Send</button></li>
        </ol>
    </fieldset>
</form>
</article>
```


Aggiungiamo subito dopo anche il codice per scrivere un nuovo messaggio:
```
<article class="article clearfix send_message_area hide">
    <form id="form_message" class="form_box">
        
        <fieldset class="fieldset">
            <ol>
                <li class="left">
                    <label class="label" for="message">Inserisci il messaggio</label><br>
                    <input class="input" id="message" name="message" type="text" placeholder="nuovo messaggio" required autofocus>
                </li>
                <li><br><button class="submit" type=submit>Send</button></li>
            </ol>
        </fieldset>
    </form>
</article>
```


I moduli appena inseriti sono dei semplici input type:text con relativo submit per inviare i dati al server.


Effettuati questi passaggi il risultato ottenuto sarà molto simile a questo:

