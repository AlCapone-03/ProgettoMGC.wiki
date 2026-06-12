# Limiti e responsabilità

L'architettura del progetto, l'implementazione di classi e interfacce della logica di gioco e dei controller sono frutto di lavoro proprio. Gli strumenti di AI non hanno prodotto autonomamente parti dell'applicazione ma sono stati impiegati come supporto sugli aspetti di configurazione e sulle scelte di progetto, e come acceleratori della scrittura ripetitiva. Ogni contributo generato è stato compreso, verificato e modificato dove necessario prima dell'integrazione nel progetto.

Nello sviluppo del progetto sono stati utilizzati 2 strumenti di IA, Claude e GitHub Copilot, per svolgere le seguenti attività:

### Claude

* Brainstorming e applicazione del contesto: Analizzare gli elementi di distinzione di un gioco RPG e comprendere il contesto e la struttura generale che lo caratterizza; Scrittura dei log e delle descrizioni delle entità a tema Pirati dei Caraibi.

* Configurazione dell'applicazione: Supporto nella configurazione di Gradle per il building e l'esecuzione del progetto con le corrette dipendenze e plugin di JavaFX, in modo da rispettare il requisito d'avvio tramite i due  comandi ./gradlew build e ./gradlew run.

* Sistema di salvataggio con Hibernate: Supporto nella configurazione della persistenza presente in `hibernate.cfg.xml` e il confronto sulle scelte di mapping delle entità, in particolare le strategie di ereditarietà e le relazioni a cascata nei salvataggi. Da ciò è nata la decisione di persistere soltanto l'elenco delle isole con boss sconfitto e derivare da lì le altre informazioni, meccanismo poi implementato e integrato autonomamente nel progetto.

* Bilanciamento delle entità e struttura delle meccaniche di gioco: Suggerimenti vari sui valori delle statistiche di base delle classi, formule di scaling del livello, probabilità degli eventi, moltiplicatori di rarità; e confronto sulla struttura generale delle meccaniche come la progressione lineare tra le isole, le fasce di pericolo, l'economia di oro e oggetti. I valori proposti sono poi stati testati durante le prove di gioco e quelli definitivi sono raccolti nella classe `Costanti`, nell'enumerazione `ClassePersonaggio`, nei costruttori dei nemici e nella `FactoryOggetto`.

### GitHub Copilot

* Implementazione di getter e setter delle classi.

* Suggerimenti di completamento dei metodi durante l'implementazione.

* Debug sugli errori di configurazione del sistema.