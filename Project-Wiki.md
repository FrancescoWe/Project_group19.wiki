### Project: Creazione di un'applicazione web che permetta di visualizzare le previsioni meteo e creare un itinerario meteo.

GROUP ID: 19

Team Members: 
* Nicolò Monico
* Leonardo D'Incau
* Giacomo Catelan
* Francesco Weikmann


Documenti:
* Link al Brainstorming Workshop (Milestone #1): https://docs.google.com/document/d/1kYH2Dth2luUpbX5-MAFTuJcH1-hBqv4gLQen7TxRH5Y/edit?usp=sharing
* Link alla DEMO Heroku:  https://serene-beach-56442.herokuapp.com/
* Link ad Apiary: https://app.apiary.io/apiproject19/editor
* Link allo sprint backlog (tre fogli, uno per sprint#1, uno per lo sprint #2 e uno per i Test cases): https://docs.google.com/spreadsheets/d/10RU3OLIkrngLfuIs1sQEOZFotOalWzKq79I0QeyoKMA/edit?usp=sharing
* Link al Database: https://cloud.mongodb.com/v2/5fa6ba668235471d2391fb9e#clusters

***
### Informazioni generali sul progetto
Il nostro gruppo vorrebbe presentare come prodotto un sito web che idealmente permetta di consultare il meteo di una città ricercata dall'utente. In particolare, le features finali dovrebbero riguardare:

1. Ricerca del meteo attuale
2. Ricerca del meteo nell'arco di un tempo predeterminato (fino a 5 giorni più avanti, considerando anche scarsa la attendibilità dei dati successivi)
3. Ricerca del meteo di un itinerario di città (per permettere di verificare il meteo di tutte le città inserite, utile ad esempio per un viaggio)
4. Registrazione e Login utente per poter salvare i propri itinerari meteo

Per cercare il meteo attuale, dopo essere entrati nel sito, basterà scrivere il nome di una città e poi premere sul tasto search, così da visualizzare a schermo il meteo del giorno corrente e il meteo dei 5 giorni successivi.
Per visualizzare gli itinerari, invece, si dovrà essere registrati e loggati al sito. Dopo aver effettuato il login, infatti, l'utente vedrà comparire in alto la scritta "Your Itineraries", che, se premuta, rimanderà alla pagina di gestione (e dunque creazione) degli stessi.

Per avviare l'applicazione in locale, digitare il comando "npm run dev" all'interno della cartella "client" e aprire il proprio browser su "localhost:3000".

***
### Variazioni rispetto alla prima milestone
A differenza della prima milestone, nel progetto non verrà effettuato un login tramite Google, bensì tramite database creato appositamente (anche se la grafica del login è da migliorare e concludere). Sarà necessaria dunque una registrazione che determinerà l'inserimento di un utente nel database stesso. Il login non è necessario per la ricerca del meteo: la sua utilità è strettamente legata alla creazione di un itinerario. Non sarà possibile ricevere notifiche.

L'applicazione mostrerà a schermo le informazioni del meteo riguardo un arco di 5 giorni. 
L'itinerario è in fase di sviluppo, tuttavia si cercherà di renderlo presente.

La visione della Mappa per ora non è disponibile, stiamo ancora valutando se sia una feature effettivamente utile e ricercata dall'utente. Prima di implementarla, dunque, preferiamo focalizzarci sugli aspetti del meteo e dell'itinerario sopra citati.

Durante il secondo sprint è stato deciso di non implementare questa feature in quanto ritenuta poco necessaria.

***
### Scrum meeting
Negli scrum meeting iniziali sono emersi problemi riguardanti soprattutto le nozioni base, in quanto era necessario capire a pieno le funzionalità Push, Pull e Merge per poter lavorare in maniera corretta e senza sovrascrivere i dati dei colleghi.

Durante gli scrum meeting successivi sono sorte delle problematiche soprattutto dovute ai nuovi argomenti che tutto il team aveva bisogno di comprendere durante lo svolgimento del corso. Al fine di risolvere la questione è stato deciso di lavorare in gruppo a più parti dell'applicazione, cercando quindi di comprendere le varie sfaccettature della struttura del progetto. Una volta assimilati i concetti fondamentali, i vari compiti sono stati divisi tra i membri del progetto (come si evince dallo sprint backlog, nonostante i push alla repository siano stati fatti individualmente). Il daily scrum è stato molto utile per affrontare insieme i problemi riscontrati nella fase individuale.

A seguito di alcuni scrum meeting in cui sono state riscontrate delle difficoltà nell'uso di branch, il gruppo ha deciso di lavorare su un unico branch (quello principale) a "turno" in modo da evitare errori che sono stati riscontrati nella prima fase di sviluppo (che hanno causato delle perdite di dati).

Sono emerse inoltre diverse difficoltà riguardanti l'uso di apiary: infatti per il momento, sono presenti solo alcune informazioni, in quanto il progetto è ancora in fase di sviluppo.

Durante il secondo sprint, i daily scrum sono serviti a lavorare in gruppo per la realizzazione di una grafica che soddisfasse tutti i componenti dello stesso.

***
### Organizzazione repository
Nella cartella "group_19" sono presenti i file "server.js", "app.js" e il resto delle cartelle del progetto. Il file "server.js" permette di collegarsi al server tramite la porta di ambiente del sistema o, alternativamente, la porta 3000, mentre il file "app.js" permette di gestire i middleware, la connessione con il database e la loro interazione con l'interfaccia html.

Le cartelle presenti alla base del progetto sono:

* static: contiene il file "script.js", in cui è definita la logica in JavaScript, il file "index.html" che consiste nell'interfaccia web dell'applicazione, e il file "itinerary.html", che rappresenta una bozza dell'interfaccia web riguardante la gestione degli itinerari.

* testing: contiene i file necessari ai test di Jest.

* client: contiene i file relativi a React, per l'interfaccia utente.

* api

La cartella "api" a sua volta contiene:

* la cartella "models", che contiene gli schemi utilizzati da mongoose e dal database.
* la cartella "routes", che contiene i vari metodi (Get, Post, Delete, ...) per gli oggetti presenti nel database.

***
### Strategia di branching
Come già spiegato, la nostra strategia di branching consiste nell'utilizzare solamente il main branch. Questa decisione è scaturita dal fatto che il lavoro viene spesso eseguito in gruppo dopo ogni scrum meeting, pertanto i push e i pull vengono definiti dall'intero team in video-conferenza. Inoltre, un iniziale disguido nell'utilizzo di un branch a testa ci ha indotto a sostenere che fosse più sicuro lavorare in questo modo per evitare sovrascrizioni di dati. Questo ci ha permesso di avere un codice "pulito" e di rimanere sempre aggiornati senza problemi di merge o altro.

***
### Definition of Done 1
Per il primo sprint, la nostra Definition of Done indica un sistema che risponde alle specifiche di base. Se l'applicazione risponde correttamente e riporta i dati scelti allora significa che è pronta all'utilizzo. Ciò non significa quindi che non sia soggetta a migliorie, ma che risponda nella maniera corretta e permetta all'utente di ottenere dei dati validi. La "Done" indica quindi la soddisfazione dei requisiti del progetto che si ha in mente, successivamente vengono apportate le migliorie. In particolare:
1. Requisito base del sito soddisfatto (ricerca di una città e restituzione del relativo meteo corrente)
2. Codice rivisto e testato
3. Codice commentato
4. Interfaccia grafica di base, non avanzata (necessaria solo per verificare il funzionamento effettivo dell'applicazione web)
5. Possibilità di effettuare login
6. Implementazione database online tramite MongoDB
7. Inizio dell'implementazione della funzione itinerario

***
### Sprint 1

* Link al primo sprint backlog: https://docs.google.com/spreadsheets/d/10RU3OLIkrngLfuIs1sQEOZFotOalWzKq79I0QeyoKMA/edit?usp=sharing

Nel primo Sprint, il nostro obiettivo era quello di fornire una applicazione web con le funzionalità di base derivate dalla prima milestone, ovvero:
1. Meteo corrente di una città qualsiasi
2. Meteo "settimanale" di una città qualsiasi
3. Login da parte di un utente

La nostra prima release comprende dunque queste tre funzionalità .
Inoltre ci siamo predisposti per poter completare un "itinerario meteo" nel secondo Sprint, iniziando ad implementarlo già durante il primo.

Le problematiche riscontrate nel primo sprint riguardano soprattutto la divisione dei compiti e l'implementazione delle API nel progetto. 
La divisione dei compiti è stata complessa in quanto ci siamo trovati a dover dare vita a un'applicazione senza aver "mai" messo mano a delle API, risultando quindi più difficile del previsto.  

Un'altra problematica è stata quella di decidere quale API inserire all'interno del nostro progetto, poichè avendo deciso di creare un'applicazione web riguardante le previsioni meteo, abbiamo dovuto ottenere i dati da una API esterna (per avere una determinata veridicità dei dati, non potendoci procurare autonomamente le previsioni meteo giorno per giorno). Per ovviare a ciò abbiamo deciso, per l'appunto, di implementare delle API riguardanti un itinerario meteo che viene inserito nel database e quindi fornito all'utente tramite il nostro sito web.

***
### Definition of Done 2
Per il secondo sprint, la nostra Definition of Done indica una applicazione web di aspetto gradevole e performante. L'applicazione risponde correttamente e riporta i dati scelti. In particolare:
1. Ricerca di una città e restituzione del relativo meteo corrente e dei 5 giorni successivi tramite homepage (utilizzando il tasto search)
2. Login e Logout funzionanti, modifica account tramite pagine e tasti relativi
3. Aggiunta itinerari tramite pagina specifica presente solo in caso di login

***
### Sprint 2

* Link al secondo sprint backlog: https://docs.google.com/spreadsheets/d/10RU3OLIkrngLfuIs1sQEOZFotOalWzKq79I0QeyoKMA/edit?pli=1#gid=2000087730

Nel secondo Sprint, il nostro obiettivo è stato quello di costruire la parte di frontend del nostro sito utilizzando REACT, una libreria JS adatta alla costruzione di UI.
La nostra release comprende dunque le funzionalità indicate nel primo Sprint  (alcune delle quali migliorate), unite a quella dell'itinerario.

Non si sono manifestate particolari difficoltà (se non riguardo la comprensione di REACT e Javascript) e il nostro metodo di costruzione della parte frontend si è sviluppato, come quello di backend, prevalentemente lavorando in gruppo, per permettere uniformità decisionale sulla grafica della nostra UI.
Abbiamo inoltre modificato parte del backend per renderlo più duttile per la parte di frontend.

Le uniche piccolezze da sottolineare sono: 
* Se una pagina viene refreshata, l'utente rimane loggato ma i suoi dati saranno visibili solo se si cambierà pagina e si ritornerà a quella che si voleva visionare.

* Se l'utente nella Home vuole cercare il meteo di una città, potrà farlo tramite la pressione del tasto "Search" e non tramite la pressione del key "Enter".
