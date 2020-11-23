### In questa sezione esponiamo l'organizzazione della nostra repository e il suo contenuto.
Nella cartella "group_19" sono presenti i file "server.js", "app.js" e il resto delle cartelle del progetto. 
Il file "server.js" permette di collegarsi al server sulla tramite localhost:3000 o sulla porta di "ambiente" del sistema, mentre il file "app.js" permette di gestire i middleware, la connessione con il database e la loro interazione con l'interfaccia html.

Le cartelle presenti alla base del progetto sono:

* static: contiene il file "script.js", in cui è definita la logica in JavaScript, e il file "index.html" che consiste nell'interfaccia web dell'applicazione.

* testing: contiene i file necessari ai test di Jest.

* api

La cartella api a sua volta contiene:
* la cartella models, che contiene gli schemi utilizzati da mongoose e dal database.
* la cartella routes, che contiene i vari metodi (Get, Post, ...) per gli oggetti presenti nel database.



