# is2-project

Progetto del corso di Ingegneria del Software 2 del corso di laurea in Informatica dell'università degli studi di Trento.

Gruppo #22

## Breve descrizione del progetto

L'applicazione consiste in una web app (composta da un front-end in bootstrap e javascript e delle api restful) che permette ad una comunità di utenti di valutare e recensire libri da loro letti, per poi creare eventuali discussioni inerenti ad un libro.

## Componenti del gruppo

|Nome|Matricola|Username|
|---|---|---|
|Carlo Ramponi|201720|[CarloRamponi](https://github.com/CarloRamponi)|
|Nicola Salsotto|200585|[NicoVarg99](https://github.com/NicoVarg99)|
|Matteo Giangrasso|201654|[johnfat5](https://github.com/johnfat5)|
|Irini Fjora|202251|[fjob45](https://github.com/fjob45)|
|Christian Stefani|204310|[stefanichristian](https://github.com/stefanichristian)|

### Links

[Heroku](https://group22-is2.herokuapp.com/)

Specifiche API: [Apiary](https://is2project1.docs.apiary.io/), [SwaggerHub](https://app.swaggerhub.com/apis-docs/is2-group22/books-reviews/1.0)

[Github repo](https://github.com/Is2-project/is2-project)

[Github wiki](https://github.com/Is2-project/is2-project/wiki/Home/)


### Architettura

L'architettura della nostra applicazione è quella tipica di un'applicazione di tipo RESTful, ossia c'è un web server che espone delle API che comunincano tramite il protocollo HTTP e utilizzando il formato JSON con un front-end in HTML/Javascript.

L'intera applicazione è gestita da `express`, un modulo di `nodejs` per gestire un webserver, che gestisce sia la parte di front-end, che il back-end (APIs).

![RESFful API architecture](images/architecture.png)

### Repository

Il repository è stato organizzato in questo modo:
- `/`:
  - README.md, un file contente una piccola descrizione del progetto e alcune informazioni utili
  - LICENSE.md, il file della licenza, nel nostro caso la GPL v3
  - file di configurazione del pacchetto `npm` (package.json, package-lock.json, ...)
  - `index.js`, punto di entrata della applicazione che si occupa di includere tutti gli altri file ed avviare il webserver
- `/lib`: tutti i file javascript che si occupano del backend
- `/views`: tutti i file HTML/JavaScript del front-end

### Branching

Il branch principale è il `main`, ogni qualvolta qualcuno inizia ad implementare un nuova funzionalità, questa viene implementata su un branch apposito che parte dalla versione più recente del branch `main`.

Una volta che la feature viene completamente implementata e testata viene eseguito il merge con il branch principale.

![Branching graph](images/network.png)

## Definition of Done (DoD)

Il progetto si ritiene concluso quando si avrà un'applicazione web funzionante, deployata su heroku, che avrà le seguenti funzionalità:
- Gestione utenti:
  - registrazione
  - login
  - logout
  - assegnazione di titoli ad utenti più esperti, ossia utenti che hanno scritto molte recensioni e che ricevuto molteplici feedback positivi
- Gestione libri:
  - creazione di un libro
  - navigazione nei libri presenti con la possibilità di applicare filtri
- Gestione recensioni
  - creazione di una recensione
  - modifica o eliminazione di una recensione (da parte dello stesso utente che l'ha creata)
  - visualizzazione delle recensioni associate ad un libro
  - visualizzazione delle recensioni scritte da un utente
  - valutazione (positiva/negativa) della recensione di un altro utente
  - creazione di una discussione riguardante una recensione

## Sprint #1

### Sprint goal
Questo primo sprint è considerato terminato quando si avrà un'applicazione funzionante, deployata su heroku, che ha le seguenti funzionalità:
- Gestione utenti:
  - registrazione
  - login
  - logout
- Gestione libri:
  - creazione di un libro
  - navigazione nei libri presenti con la possibilità di applicare filtri
- Gestione recensioni
  - creazione di una recensione
  - modifica o eliminazione di una recensione (da parte dello stesso utente che l'ha creata)
  - visualizzazione delle recensioni associate ad un libro
  - visualizzazione delle recensioni scritte da un utente

### Sprint planning

[Sprint backlog, planning & burndown chart](https://docs.google.com/spreadsheets/d/1bxlqjJNZXwKy9NjdVnPg2Xtci3g35qqAuLHYI5seYdM/edit?usp=sharing)

[Project board](https://github.com/Is2-project/is2-project/projects/1)

### Dinamiche di gruppo

Il gruppo si trovava all'inizio di ogni giornata "lavorativa" per definire quello che era stato fatto la giornata precedente, i problemi che sono stati riscontrati e quello che sarebbe stato fatto durante quella giornata.
In queste sessioni sono emerse diverse difficoltà meramente implementative che sono state chiarite e risolte con l'aiuto degli altri componenti del team.

Nella divisione delle task il team si è diviso in due gruppi più piccoli, uno si sarebbe occupato delle task riguardanti utenti e autenticazione, mentre l'altro delle task riguardanti la gestione di libri e recensioni.

Non sono stati riscontrati problemi riguardanti la gestione dei gruppi di lavoro e suddivisione delle task

### Test cases

[Test cases](https://docs.google.com/spreadsheets/d/1mTJPsM5DPcOer__JYMaARqjDF0Ts4TZEHRQk_bJFkGM/edit?usp=sharing)

In questo documento sono presenti tutti i test cases riguardanti le funzionalità dell'applicazione (front-end e back-end)

### Sprint Demo

Una demo del applicazione è disponibile su [Heroku](https://group22-is2.herokuapp.com/).
Per provare l'applicazione in locale questi sono i passi da seguire:
- Clonare il repository:

  ```
  git clone https://github.com/Is2-project/is2-project.git
  ```
- Installazione delle dipendenze

  ```
  npm install
  ```
- Configurazione:
  Per poter avviare il server in locale bisogna creare un file di configurazione, chiamato `secrets.json`, nella root del progetto. Ecco il contenuto del file:

  ```
  {
    "mongodb_url": "URL",
    "mongodb_test_url": "URL",
    "jwt_key_passphrase": "PASSPHRASE",
    "jwt_key_public": "PUB KEY",
    "jwt_key_private": "PRIVATE KEY"
  }
  ```
  Dove:
    - `mongodb_url` è l'url di connessione al database mongo
    - `mongodb_test_url` è l'url di connessione al database mongo che verrà utilizzato da `npm test` (non obbligatorio)
    - `jwt_key_passphrase` è la password per decodificare la chiave privata che verrà utilizzata per firmare i token JWT
    - `jwt_key_public` è la chiave pubblica (formato PEM) per i token JWT
    - `jwt_key_private` è la chiave privata (formato PEM) per i token JWT
- Avvio del server

  ```
  node index.js
  ```
A questo punto l'applicazione è raggiungibile a [http://localhost:8000](http://localhost:8000), oppure sulla porta specificata nella variabile d'ambiente `PORT`

### Sprint retrospective

Considerando il fatto che i vari componenti del team avevano skills tecniche diverse, il primo sprint è andato abbastanza bene.
È forse stato dedicato più tempo del dovuto ai daily scrum meetings proprio per risolvere problematiche di questo tipo, ma nelle ultime giornate tutti i componenti hanno iniziato a lavorare abbastanza autonomamente, prevediamo quindi che nel prossimo sprint non ci sarà più questo problema.

Lo sprint goal è stato quasi interamente raggiunto, ci sono alcune piccole mancanze, che verrano inserite nel secondo sprint. Tra cui:
- modifica o eliminazione di una recensione (da parte dello stesso utente che l'ha creata)
- visualizzazione delle recensioni scritte da un utente
- modifica dei dati personali di un utente 

Una volta testata l'applicazione nel suo insieme abbiamo notato qualche mancanza che non era stata pensata in fase di progettazione, ad esempio:
- un api per capire se si è fatto il login e in caso positivo che restituisce le informazioni dell'utente corrente
- il fatto che un utente non possa inserire più di una recensione per uno stesso libro

Queste due modifiche verranno inserite nel secondo sprint.

## Sprint #2

### Sprint goal
Il goal di questo sprint è portare a termine le funzionalità che non si erano implementate nello sprint #1, aggiungere la persistenza dei dati (Database con MongoDB), l'autenticazione sicura (JWT), la Continuous Integration (test con Jest, eseguiti su Travis e deploy su Heroku) e alcune piccole features come:
- Esprimere giudizi verso recensioni scritte da altri utenti (like/dislike)
- Conoscere il "livello" degli altri utenti in modo da capire se le recensioni che scrivono sono sincere e affidabili

### Sprint planning

[Sprint backlog, planning & burndown chart](https://docs.google.com/spreadsheets/d/1bxlqjJNZXwKy9NjdVnPg2Xtci3g35qqAuLHYI5seYdM/edit?usp=sharing) (stesso documento dello sprint #1, selezionare foglio relativo a sprint #2)

[Project board](https://github.com/Is2-project/is2-project/projects/2)

### Dinamiche di gruppo

Come nello sprint #1

### Test cases

[Test cases](https://docs.google.com/spreadsheets/d/1mTJPsM5DPcOer__JYMaARqjDF0Ts4TZEHRQk_bJFkGM/edit?usp=sharing) (Documento sprint#1 aggiornato)

In questo documento sono presenti tutti i test cases riguardanti le funzionalità dell'applicazione (front-end e back-end)

I test per il backend sono stati scritti utilizzando la libreria Jest e vengono eseguiti automaticamente dal servizio Travis che, in caso di successo, esegue il deploy dell'applicazione su Heroku in maniera automatica.

### Sprint Demo

Una demo del applicazione è disponibile su [Heroku](https://group22-is2.herokuapp.com/).
Per provare l'applicazione in locale questi sono i passi da seguire:
- Clonare il repository:

  ```
  git clone https://github.com/Is2-project/is2-project.git
  ```
- Installazione delle dipendenze

  ```
  npm install
  ```
- Configurazione:
  Per poter avviare il server in locale bisogna creare un file di configurazione, chiamato `secrets.json`, nella root del progetto. Ecco il contenuto del file:

  ```
  {
    "mongodb_url": "URL",
    "mongodb_test_url": "URL",
    "jwt_key_passphrase": "PASSPHRASE",
    "jwt_key_public": "PUB KEY",
    "jwt_key_private": "PRIVATE KEY"
  }
  ```
  Dove:
    - `mongodb_url` è l'url di connessione al database mongo
    - `mongodb_test_url` è l'url di connessione al database mongo che verrà utilizzato da `npm test` (non obbligatorio)
    - `jwt_key_passphrase` è la password per decodificare la chiave privata che verrà utilizzata per firmare i token JWT
    - `jwt_key_public` è la chiave pubblica (formato PEM) per i token JWT
    - `jwt_key_private` è la chiave privata (formato PEM) per i token JWT
- Avvio del server

  ```
  node index.js
  ```
A questo punto l'applicazione è raggiungibile a [http://localhost:8000](http://localhost:8000), oppure sulla porta specificata nella variabile d'ambiente `PORT`

### Sprint retrospective

Come previsto nello sprint retrospective dello sprint #1, la gestione del lavoro in questo sprint è risultata molto più facile e ogni membro del team lavorava in quasi totale autonomia.
Non si sono riscontrati particolari problemi nella gestione del team, nella suddivisione del lavoro e nello sviluppo del software.

Le funzionalità previste nello sprint planning sono state completamente sviluppate, ma non tutte le funzionalità che si erano inizialmente previste (nella fase di ideazione) sono state incluse.
In particolare non siamo riusciti ad implementare (per questioni di tempo) la parte relativa alle discussioni legate alle recensioni.