Jack Sparrow's Curse è un RPG a turni ambientato ne mondo deI Pirati dei Caraibi, realizzato come progetto per il corso di Modellazione e Gestione della Conoscenza. Il giocatore crea un personaggio scegliendo una classe, naviga tra le quattro isole maledette, affronta battaglie, scopre tesori e acquista dai mercanti, sale di livello e sfida il Kraken di ogni isola per sbloccare la rotta verso quella successiva, fino allo scontro finale a Isla Cruces.

L'applicazione è sviluppata in Java, usa JavaFX per l'interfaccia grafica e Hibernate con SQLite per la persistenza con la gestione delle dipendenze gestita da Gradle.

## 1. Funzionalità implementate

1.1 Creazione del personaggio:
All'avvio di una nuova partita il giocatore inserisce un nome e scegli una tra le 3 classi disponibili in base alla una descrizione che mostra le caratteristiche principali.

1.2 Navigazione sulla mappa:
La mappa è composta da quattro isole, ognuna con un ordine di sequenza, un livello consigliato e un boss (un Kraken di livello fisso). La schermata di navigazione mostra esclusivamente le rotte che partono dall'isola corrente e conducono a isole sbloccate; la progressione è quindi lineare nello sblocco, ma libera negli spostamenti tra le isole già aperte. Scegliendo una rotta, il giocatore si sposta sull'isola di destinazione e, con la probabilità di incontro della rotta, viene generato un evento

1.3 Esplorazione dell'isola:
Una volta raggiunta un'isola è possibile esplorarla per e affrontare gli eventi che vengono generati con un pericolo calcolato più ci si addentra nell'arcipelago, più l'esplorazione diventa rischiosa.

1.4 Generazione di eventi casuali:
Il tipo degli eventi possibili che possono essere generati sono 4 e viene estratto in funzione del pericolo, secondo tre fasce:

* Battaglia: viene generato un nemico scelto casualmente tra quelli associati all'isola di destinazione, con statistiche scalate sul livello del giocatore.
* Tesoro: il giocatore trova un forziere contenente oro, e con probabilità del 60% anche un oggetto generato casualmente. Se l'inventario è pieno l'oggetto va perso.
* Mercante: viene generato un catalogo di 4 oggetti casuali acquistabili ciascuno al proprio valore. Per ogni oggetto si apre una finestra di dialogo con la scelta Compra/Salta.
* Evento vuoto: la navigazione o l'esplorazione si concludono senza incontri.

1.5 Combattimento:
La battaglia è uno scontro 1v1 a turni dove il giocatore sceglie una tra le 3 azioni disponibili:

* Attacca: infligge un colpo al nemico, che, se sopravvive, contrattacca;
* Usa oggetto: apre l'elenco degli oggetti consumabili, selezionandone uno l'effetto viene applicato e l'oggetto consumato;
* Fuggi: prova a fuggire dallo scontro, in caso di successo la battaglia termina senza ricompense né penalità altrimenti il nemico colpisce (la fuga è disabilitata contro i boss).

La battaglia termina con 3 possibili esiti:

* Vittoria: il giocatore guadagna l'esperienza e l'oro rilasciati dal nemico, recupera HP pari alla metà dei danni subiti durante lo scontro e se è fortunato ottiene anche un oggetto generato casualmente. Se l'inventario è pieno il drop viene scartato silenziosamente.
* Sconfitta: la partita in corso è persa a meno di un salvataggio precedente.
* Fuga riuscita: si torna alla schermata di navigazione vivi ma senza ricompense.

1.6 I boss e la progressione tra le isole:
È possibile sfidare il boss dell'isola tramite un pulsante dedicato, la vittoria contro il boss: marca il boss dell'isola come sconfitto; sblocca l'isola successiva aprendo nuove rotte; il boss sconfitto è il Kraken di livello 30 (quello di Isla Cruces), il gioco è completato e si apre la schermata di vittoria con il riepilogo della partita.

1.7 Esperienza e livelli:
Una volta accumulata l'esperienza necessaria per il passaggio di livello vengono conferiti +20 HP massimi, +5 attacco, +3 difesa; quando l'esperienza accumulata supera più soglie in un colpo solo, i passaggi di livello vengono applicati a cascata.

1.8 Gestione degli oggetti dell'inventario:
L'inventario ha una capienza massima di 20 slot e ospita due famiglie di oggetti:

* Consumabili: utilizzabili una volta sola, dall'inventario o in battaglia.
* Equipaggiamenti: il giocatore può equipaggiare al massimo un oggetto per tipo dall'inventario. L'arma aggiunge il proprio bonus all'attacco, l'armatura alla difesa; la reliquia ha un effetto speciale attualmente solo descrittivo. Gli oggetti equipaggiati restano nell'inventario, se scartati vengono rimossi anche dall'equipaggiamento e se ne viene equipaggiato uno nuovo si sostituisce automaticamente quello dello stesso tipo.

1.9 Salvataggio, caricamento ed eliminazione:
In qualsiasi momento si può salvare la partita scegliendo il nome di un nuovo salvataggio, se ne esiste già uno con lo stesso nome viene sovrascritto con i dati e la data correnti; dopo il salvataggio si viene reindirizzati al menu. Si può caricare una partita salvata grazie ad un'etichetta identificativa ed eliminare un salvataggio tramite l'apposito bottone protetto da una finestra di conferma. Il caricamento ripristina il giocatore, ricostruisce lo stato di avanzamento della mappa e riapre la navigazione sull'isola salvata.

## 2. Responsabilità individuate

L'architettura del progetto è basata sul pattern MVC, esteso con i layer di servizio, persistenza e l'implementazione del design pattern Factory per la creazione delle entità.

* Le classi appartenenti al layer Model:
rappresentano le entità del gioco ma senza contenerne le regole e le meccaniche. Vengono descritte le proprietà di personaggi, oggetti, isole, rotte, ma anche gli oggetti che descrivono battaglie ed eventi espongono il proprio stato e le operazioni eseguibili su di loro. Le classi che descrivono isole, rotte, battaglie, eventi e salvataggi consentono di rappresentare il contesto del gioco e le informazioni da persistere nel database. 

* Le classi appartenenti al layer Service:
coordinano le entità del model e si parlano tra loro solo tramite interfacce per eseguire tutte le operazioni, applicando le regole di dominio del gioco. 

* Le classi appartenenti al layer Repository:
implementano le operazioni per garantire la persistenza dei salvataggi contenenti i dati di gioco (giocatore, isola, inventario...); espongono le operazioni CRUD e le query di dominio, nascondendo completamente Hibernate al resto dell'applicazione.

* Le classi appartenenti al layer Factory:
concentrano in un punto solo la creazione delle entità nascondendone i dettagli, poiché i nemici e gli oggetti hanno regole di creazione complesse, come scaling sul livello, rarità generate con procedure particolari, nomi a tema del gioco.

* Le classi appartenenti al layer Controller:
ogni controller gestisce una e una sola schermata FXML: raccoglie gli input, invoca le operazioni sui service, traduce in output gli esiti forniti dal sistema in aggiornamenti della vista e gestisce le transizioni tra le varie schermate.

* Le classi appartenenti al layer View:
espone i meccanismi necessari per rendere possibile l'interazione del sistema con l'utente, senza contenere nessuna logica. Tutti i file FXML definiscono la struttura e il layout delle schermate in modo tale da consentire una corretta interpretazione delle meccaniche di gioco da parte dell'utente.

* Le classi appartenenti al layer App:
hanno la responsabilità di configurare tutte le dipendenze dei service, repository e factory, istanziarle, fornire il punto di ingresso all'applicazione e avviarla.

* Le classi appartenenti al layer Exception:
3 eccezioni che identificano le violazioni delle regole di dominio del gioco dagli errori imprevisti, permettendo ai controller di gestirle in modo mirato evitando crash inattesi.

## 3. Classi e interfacce sviluppate

3.1 Package `app`:

* `MainApplication`: inizializza Hibernate, costruisce AppConfig, carica la schermata iniziale del menu iniettandole la configurazione, e registra la chiusura ordinata di Hibernate alla chiusura della finestra di JavaFX.

* `AppConfig`: vengono istanziate le classi factory, repository e service tramite i relativi costruttori. Costruisce inoltre la mappa di gioco creando le 4 isole, assegna a ciascuna i nemici incontrabili, sblocca Tortuga e definisce le 8 rotte. Viene creato una sola volta all'avvio e passato di controller in controller.

3.2 Package `controller`:

* `ControllerMenu`: permette di iniziare la partita passando alla schermata di creazione del personaggio; mostrare/nascondere il pannello dei salvataggi contenente per ciascuno il pulsante di caricamento con etichetta identificativa e il pulsante Elimina; chiudere l'applicazione.

* `ControllerCreaPersonaggio`: Gestisce la creazione del personaggio attraverso un listener che aggiorna descrizione e statistiche della classe selezionata. Una volta scelta la classe valida il nome crea il `Giocatore` tramite l'apposito service e apre la navigazione.

* `ControllerNavigazione`: Aggiorna il pannello del personaggio e quello dell'isola corrente; costruisce dinamicamente i pulsanti delle rotte disponibili interrogando il service di navigazione. Delega inoltre al service la generazione degli eventi e ne smista la gestione in base al tipo; avvia il combattimento contro il Kraken dell'isola; apre la schermata dell'inventario; chiede il nome dello slot con una finestra di dialogo per permetterne il salvataggio e torna al menu. Tutti quello che succede viene annotato nel "Diario di bordo", il log testuale presente nella schermata.

* `ControllerBattaglia`: Conduce il combattimento inizializzando la battaglia e svolgendo i turni tramite il metodo `eseguiAzione` che delega il calcolo e la logica di esecuzione al service; logga la descrizione dell'esito; aggiorna gli HP;  quando termina la battaglia se il nemico era il boss, marca il boss come sconfitto, sblocca l'isola successiva e, se era il Kraken di livello 30, apre la schermata di vittoria, in caso di sconfitta apre la schermata GameOver; in caso di fuga mostra il pulsante per tornare alla navigazione.

* `ControllerInventario`: Gestisce la schermata dell'inventario tenendo aggiornati gli equipaggiamenti attivi e lista degli oggetti; un listener sulla selezione popola il pannello di dettaglio e mostra solo i pulsanti relativi al tipo dell'oggetto, delegando al service il loro utilizzo.

* `ControllerGameOver`: Gestisce la schermata di sconfitta permettendo il ritorno al menu principale.

* `ControllerVittoria`: Compone il messaggio di vittoria e permette il ritorno al menu principale.

3.3 Package `exception`:

* `AzioneIrregolareException`: Segnala la violazione di una regola di gioco da parte di un'azione: inventario pieno, oro insufficiente, oggetto non utilizzabile o non posseduto, rotta non valida.

* `CombattimentoException`: Segnala un uso scorretto del ciclo di vita della battaglia, come il tentativo di eseguire un turno a battaglia già conclusa.

* `SalvataggioException`: Segnala gli errori del sistema di salvataggio: slot vuoto o inesistente, dati incoerenti.

3.4 Package `factory`:

* `IFactoryNemico`: Interfaccia che definisce il contratto per la creazione dei nemici di livello scalato in base a quello del giocatore: un metodo per ciascun tipo concreto, uno per un nemico casuale generico e uno che sceglie tra i tipi ammessi da una specifica isola.

* `FactoryNemico`: Implementazione dell'interfaccia, è l'unico punto del codice che conosce i costruttori dei nemici.

* `IFactoryOggetto`: Interfaccia che definisce il contratto per la creazione degli oggetti: un metodo per ciascun tipo e uno per la generazione casuale, tutti parametrizzati sul livello del giocatore.

* `FactoryOggetto`: Implementazione dell'interfaccia che concentra tutta la generazione procedurale: `generaRarita` estrae la rarità secondo le fasce di livello; `calcolaBonus` applica il moltiplicatore della rarità al valore base del tipo; i metodi `getNome` assegnano il nome tematico in funzione di tipo e rarità; `creaOggettoCasuale` sceglie uniformemente tra i cinque tipi. 

3.5 Package `model`:

* `Salvataggio`: Entità JPA che rappresenta lo snapshot di una partita salvata: riferimento `@OneToOne` al giocatore, nome dello slot, nome dell'isola corrente, data di salvataggio e la stringa con i nomi delle isole a boss sconfitto separati da virgola.

* `PartitaRipristinata`: Record immutabile che incapsula il giocatore ripristinato e l'isola da cui riprendere.

3.6 Package `model.battaglia`

* `BattleState`: Rappresenta lo stato di una battaglia in corso: i due personaggi che si scontrano, il numero del turno, il flag di battaglia attiva, il log interno e il totale dei danni subiti dal giocatore (utile a calcolare il recupero post-vittoria).

* `DatiTurno`: Oggetto immutabile che descrive l'esito di un singolo turno: azione scelta, danno inflitto, danno ricevuto, eventuale oggetto usato, esito della fuga e descrizione testuale per il log. Poiché i campi significativi variano a seconda dell'azione (un attacco non ha un oggetto usato, una fuga non ha un danno inflitto), la costruzione avviene tramite un Builder annidato `Builder` così da evitare costruttori telescopici e istanze in stati incoerenti.

* `RisultatoBattaglia`: Rappresenta l'esito finale di una battaglia contenendo: l'enumerazione interna `EsitoBattaglia` che distingue vittoria, sconfitta e fuga; i campi con le ricompense (XP, oro, eventuale oggetto droppato, HP recuperati). Il costruttore è privato e le istanze si creano solo con i factory method statici.

3.7 Package `model.enumerazioni`:

* `AzioneCombattimento`: Rappresenta le 3 azioni possibili in battaglia: ATTACCA, USA_OGGETTO, SCAPPA.

* `ClassePersonaggio`: Rappresenta le classi giocabili CORSARO, CAPITANO, CACCIATORE; ciascuna con le proprie statistiche di base (attacco, difesa, HP massimi).

* `Rarita`: Rappresenta i 4 livelli di rarità degli oggetti COMUNE, RARO, EPICO, LEGGENDARIO con il rispettivo moltiplicatore da applicare.

* `StatoGioco`: Enumera i macro-stati dell'applicazione MENU, ESPLORAZIONE, COMBATTIMENTO, INVENTARIO, GAME_OVER. Costituisce una base su cui estendere in futuro una gestione centralizzata dello stato (per esempio per abilitare/disabilitare azioni in base alla fase di gioco).

* `TipoEvento`: Rappresenta i tipi di evento generabili BATTAGLIA, TESORO, MERCANTE, VUOTO; è il discriminante con cui i controller smistano la gestione degli eventi senza ricorrere a catene di instanceof.

* `TipoNemico`: Classifica i nemici MARINAIO_MALEDETTO, PIRATA_SCHELETRICO, SERPENTE_MARINO, KRAKEN_BOSS; viene persistito come stringa insieme al nemico.

* `TipoOggetto`: Classifica gli oggetti ARMA, ARMATURA, CONSUMABILE, RELIQUIA; usato sia come etichette dell'inventario sia in persistenza.

3.8 Package `model.eventi`:

* `AbstractGameEvent`: Classe astratta base per tutti gli eventi: contiene il tipo di evento e una descrizione testuale pronta per il log, entrambi immutabili. Le sottoclassi aggiungono i dati specifici del proprio evento.

* `EventoBattaglia`: Evento di tipo battaglia, incapsula il nemico generato e compone la descrizione dell'incontro con nome e livello dell'avversario.

* `EventoTesoro`: Evento di tipo tesoro, incapsula l'oro trovato e l'eventuale oggetto droppato; il log si adatta alla presenza o meno dell'oggetto.

* `EventoMercante`: Evento di tipo mercante, contiene il catalogo come mappa oggetto-prezzo che viene copiato in una LinkedHashMap ed esposto come mappa non modificabile: il controller può leggerlo ma non alterarlo.

* `EventoVuoto`: Evento senza conseguenze, alla costruzione estrae a caso una tra 4 descrizioni d'atmosfera marinara da visualizzare nel Diario di Bordo

3.9 Package `model.mappe`:

* `Isola`: Rappresenta un'isola dell'arcipelago, contiene: nome, descrizione, livello consigliato, ordine nella sequenza di progressione, il proprio boss, i flag `bossSconfitto` e `sbloccata`, e la lista delle classi di nemici incontrabili.

* `Rotta`: È il collegamento orientato tra due isole (origine e destinazione), con il grado di pericolo e la probabilità di incontro.

* `MappaGioco`: Costruisce il mondo del gioco unendo le isole e le rotte, e offre le 3 operazioni di dominio: `getRotteDaIsola` restituisce le rotte in partenza da un'isola filtrate per destinazione sbloccata; `sbloccaIsolaSuccessiva` trova e sblocca l'isola con ordine di sequenza successivo; `findByNome` cerca un'isola per nome e viene usata dal ripristino dei salvataggi.

3.10 Package `model.oggetti`

* `AbstractOggetto`: Classe astratta base per gli oggeti e entità JPA (tabella `oggetti`, ereditarietà `SINGLE_TABLE` con colonna discriminatore `dtype`): id generato, nome, descrizione, valore in oro, rarità e tipo (persistiti come stringhe), livello richiesto. Definisce lo stato comune; il comportamento specifico viene definito nelle sottoclassi.

* `IUsable`: Interfaccia degli oggetti utilizzabili sul giocatore grazie all'unico metodo `usa(Giocatore)`. È il punto di estensione per qualunque effetto attivo: il service di inventario e la battaglia trattano gli oggetti utilizzabili esclusivamente attraverso questa interfaccia, senza conoscere gli effetti concreti.

* `AbstractConsumabile`: Base astratta (`@MappedSuperclass`) dei consumabili: estende `AbstractOggetto` e dichiara l'implementazione di `IUsable`, lasciando alle sottoclassi la definizione dell'effetto.

* `AbstractEquipaggiamento`: Base astratta degli equipaggiamenti: aggiunge il campo del bonus aggiuntivo della statistica.

* `PozioneSalute`: Consumabile che cura gli HP del giocatore.

* `Rum`: Secondo consumabile che cura gli HP del giocatore.

* `Arma`: Equipaggiamento che migliore l'attacco del giocatore.

* `Armatura`: Equipaggiamento che migliora la difesa del giocatore.

* `Reliquia`: Equipaggiamento pregiato con un campo aggiuntivo testuale: attualmente caratterizza l'oggetto a livello descrittivo e costituisce una base per il meccanismo d'implementazione futura degli effetti.

3.11 Package `model.personaggi`:

* `IAttackable`: Interfaccia di ciò che può essere bersaglio di un attacco.

* `IHealable`: Interfaccia di ciò che può essere curato.

* `IEntitaCombattimento`: Interfaccia per definire le operazione necessarie sulle statistiche del combattimento.

* `AbstractPersonaggio`: Classe astratta base dei personaggi ed entità JPA (tabella `personaggi`, ereditarietà `JOINED`); contiene lo stato comune (nome, HP, HP massimi, attacco, difesa, livello).

* `Giocatore`: Estende AbstractPersonaggio rappresentando il personaggio controllato dall'utente (tabella giocatori). Aggiunge esperienza, oro, classe e le due collezioni persistenti `@OneToMany` inventario e equipaggiamenti.

* `AbstractNemico`: Classe astratta base (`@MappedSuperclass`) dei nemici: aggiunge esperienza e oro rilasciati alla sconfitta e il `TipoNemico`.

* `AbstractMostroMarino`: Classe astratta intermedia per le creature marine, distinto dagli altri nemici per dare un punto di estensione per implementare futuri comportamenti comuni alla categoria.

* `KrakenBoss`: Il boss che va sconfitto per completare il gioco, ogni isola ne possiede un'istanza al livello stabilito e a Isla Cruces può comparire anche come incontro casuale.

* `MarinaioMaledetto`: Rappresenta il nemico base più debole.

* `PirataScheletrico`: Un nemico base intermedio.

* `SerpenteMarino`: Rappresenta il nemico base più pericoloso.

3.12 Package `repository`:

* `IRepository<T, ID>`: Interfaccia che definisce il contratto CRUD generico: `save`, `update`, `delete`, `findById` (che restituisce `Optional`), `findAll`. È parametrico sull'entità e sul tipo della chiave, così ogni repository specifico lo specializza senza ridefinire le operazioni di base.

* `BaseRepoHibernate<T, ID>`: L'implementazione generica del contratto con Hibernate. Ogni operazione apre una sessione, avvia una transazione, esegue, fa commit sul database e in caso di errore esegue il rollback prima di rilanciare. Il meccanismo sessione-transazione-rollback è scritto una volta sola qui, i repository concreti ereditano tutto e aggiungono solo le query di dominio.

* `IRepoGiocatore`: Estende il contratto generico per i giocatori con la query `findByNome`.

* `GiocatoreRepoHibernate`: Implementazione di `IRepoGiocatore`.

* `IRepoSalvataggio`: Estende il contratto generico per i salvataggi con `findByNomeSlot` e `findAllSlotOrderByDate`.

* `SalvataggioRepoHibernate`: Implementazione di `IRepoSalvataggio` che oltre alle query, dopo il recupero, inizializza esplicitamente le collezioni del giocatore (inventario ed equipaggiamenti) tramite `Hibernate.initialize` mentre la sessione è ancora aperta, così da evitare LazyInitializationException.

* `HibernateConfig`: È l'unico singleton del progetto, imposto dalla natura di SessionFactory che viene creata e sincronizzata alla prima richiesta a partire da `hibernate.cfg.xml`, l'accesso è condiviso tramite `getSessionFactory` e la chiusura ordinata con `shutdown`.

3.13 Package `service`:

* `IServiceCombattimento`: Interfaccia che definisce il contratto del ciclo di vita della battaglia.

* `GestoreTurno`: Contiene la meccanica del singolo turno, separata dal service per separare i compiti. Il service gestisce il ciclo di vita del combattimento mentre GestoreTurno: gestisce l'azione con uno `switch` sull'enumerazione del tipo di azione: l'attacco calcola il danno lo applica e fa contrattaccare il nemico se sopravvissuto accumulando i danni subiti; l'uso di un oggetto delega al service di inventario; la fuga riesce con probabilità del 50% e termina la battaglia, mentre il fallimento espone al contrattacco del nemico. Ogni ramo produce un `DatiTurno` costruito col Builder.

* `ServiceCombattimento`: Implementazione dell'interfaccia, costruita sulle sue collaborazioni: il GestoreTurno per la meccanica dei turni, il service di livello per l'esperienza, quello di inventario per i drop, la factory di oggetti per generarli.

* `IServiceEvento`: Interfaccia che definisce il contratto della generazione degli eventi con `generaEventoNavigazione` e `generaEventoEsplorazione`.

* `ServiceEvento`: Implementazione dell'interfaccia: la navigazione supera prima il test della probabilità d'incontro della rotta e genera gli eventi grazie a `calcolaTipoEvento` e i metodi privati `creaEventoBattaglia`, `creaEventoTesoro` e `creaEventoMercante` che costruiscono gli eventi appoggiandosi alle factory.

* `IServiceInventario`: Interfaccia che definisce il contratto delle operazioni sull'inventario: `aggiungiOggetto`, `rimuoviOggetto`, `usaOggetto` e `acquista`.

* `ServiceInventario`: Implementazione dell'interfaccia che fa rispettare le regole : l'aggiunta rifiutata con l'inventario pieni; l'uso verifica che l'oggetto sia utilizzabile e presente nell'inventario, applica l'effetto e consuma l'oggetto rimuovendolo; l'acquisto verifica la disponibilità di oro, aggiunge l'oggetto e scala l'oro corrispondente al prezzo dell'oggetto.

* `IServiceLivello`: Interfaccia che definisce il contratto della progressione dei livelli: `aggiungiEsperienza`, `getXpLivelloSuccessivo`, `saleDiLivello`.

* `ServiceLivello`*: Implementazione dell'interfaccia.

* `IServiceNavigazione`: Interfaccia che definisce il contratto della navigazione con in particolare `naviga` ed `esplora`.

* `ServiceNavigazione`: Implementazione dell'interfaccia, `getRotteDisponibili` delega alla mappa il filtro sulle destinazioni sbloccate; `naviga` valida la rotta con `controllaRotta`, sposta il giocatore e fa generare l'evento al service degli eventi nell'isola di arrivo; `esplora` calcola il pericolo e genera l'evento corrispondente.

* `IServiceSalvataggio`: Interfaccia che definisce il contratto della persistenza della partita: `salva`, `ripristinaPartita`, `elimina`, `getSalvataggiByDate`.

* `ServiceSalvataggio`: Implementazione dell'interfaccia. Valida gli argomenti, serializza i nomi delle isole con il boss sconfitto in una stringa separata da virgole, gestisce la sovrascrittura degli slot e ricostruisce lo stato della mappa al caricamento di una vecchia partita derivando lo sblocco delle isole con i boss sconfitti.

3.14 Package `view`:

7 file FXML che espongono l'interfaccia con cui l'utente può interagire con il sistema, ciascuno legato al proprio controller tramite l'attributo fx:controller: `menu.fxml` (menu principale con pannello salvataggi a comparsa), `creaPersonaggio.fxml` (form di creazione con anteprima della classe), `navigazione.fxml` (pannello con le statistiche del personaggio e dell'isola a sinistra, diario di bordo a destra), `battaglia.fxml` (personaggi e azioni a sinistra, log di battaglia a destra), `inventario.fxml` (tre colonne: personaggio ed equipaggiamento, lista oggetti, dettaglio con azioni), `gameOver.fxml` e `vittoria.fxml` (schermate finali).

3.15 `Costanti`:

Raccoglie in un unico punto come campi static final, tutti i parametri di bilanciamento del gioco: livello massimo (30), base dell'esperienza (20), incrementi per livello (HP +20, attacco +5, difesa +3), capienza dell'inventario (20), dimensione del catalogo del mercante (4), soglie di pericolo (alto ≥ 8, medio ≥ 4) e probabilità di fuga (0.50), di drop (0.35) e di oggetto nel tesoro (0.60). Ha costruttore privato perché non è istanziabile in quanto è un contenitore di configurazione.

## 4. Organizzazione dei dati e persistenza

4.1 Tecnologie e configurazione:

La persistenza è realizzata con Hibernate 6 su SQLite, con il dialetto fornito dai community dialects di Hibernate. La scelta di SQLite deriva dal requisito di eseguibilità con due comandi su qualsiasi computer: nessuna installazione, nessuna configurazione esterna. Il file `jack_sparrow_curse.db` viene creato automaticamente nella directory di lavoro alla prima esecuzione e lo schema è generato e mantenuto allineato alle entità da Hibernate. La configurazione risiede in `hibernate.cfg.xml` mentre l'accesso programmatico passa da `HibernateConfig`.

4.2 Schema delle entità:

* Gerarchia dei personaggi: AbstractPersonaggio è mappata sulla tabella "personaggi" con i campi comuni (nome, HP, HP massimi, attacco, difesa, livello); ogni classe concreta ha la propria tabella collegata per chiave primaria, con i soli campi aggiuntivi. AbstractNemico e AbstractMostroMarino sono @MappedSuperclass: contribuiscono colonne alle tabelle delle sottoclassi senza avere una tabella propria. La strategia JOINED mantiene lo schema normalizzato a fronte di sottoclassi con campi diversi.

* Gerarchia degli oggetti: Tutti gli oggetti vivono nella SINGLE TABLE "oggetti", distinti dalla colonna discriminatore dtype (ARMA, ARMATURA, RELIQUIA, POZIONE, RUM, e EQUIPAGGIAMENTO per la base astratta). Le sottoclassi aggiungono al più una colonna (bonusStatistica, cura, effettoSpeciale), quindi una tabella unica è più semplice ed efficiente delle JOIN: il caricamento di un inventario è una sola query su una sola tabella.

* Le relazioni del giocatore: Giocatore possiede due collezioni @OneToMany verso gli oggetti entrambe con CascadeType.ALL, caricamento EAGER data la dimensione dell'inventario e orphanRemoval, mappate tramite colonne di join (`giocatore_id` e `giocatore_equipaggiamento_id`) sulla tabella "oggetti".

* L'aggregato del salvataggio: Salvataggio (tabella "salvataggi") è la radice della persistenza della partita: la relazione @OneToOne verso il giocatore fa sì che l'intero grafo venga scritto, aggiornato ed eliminato come un'unità. Oltre al riferimento al giocatore, l'entità conserva 4 dati identificativi per lo slot: nome dello salvataggio, nome dell'isola corrente, la stringa dei boss sconfitti e la data.

4.3 Meccanismo di salvataggio e caricamento:

* Salvataggio: `ControllerNavigazione.onSalva` raccoglie il nome dello slot e invoca il service, che: (1) valida gli argomenti; (2) costruisce la stringa dei boss sconfitti scorrendo le isole della mappa; (3) cerca uno slot esistente con quel nome — se c'è, ne aggiorna giocatore, isola, stringa dei boss e data e lo persiste con `update` (merge); altrimenti crea un nuovo `Salvataggio` e lo persiste con `save`. Grazie al cascade, in entrambi i casi l'intero grafo del giocatore viene scritto nella stessa transazione.

* Caricamento: `ControllerMenu.caricaSalvataggio` invoca `ripristinaPartita`, che: (1) valida slot e mappa; (2) carica lo slot (eccezione parlante se inesistente); (3) ripristina lo stato della mappa derivando le isole completate dal campo isoleBossSconfitto, da cui ricava anche le rotte navigabili; (4) individua l'isola corrente per nome, segnalando come "salvataggio corrotto" il caso di un'isola non più presente; (5) restituisce la `PartitaRipristinata`. Il controller fa quindi re-inizializzare ad AppConfig il service di navigazione sull'isola ripristinata e apre la schermata di gioco con il giocatore caricato.

4.4 Gestione di sessioni e transazioni:

Ogni operazione sul database segue il pattern session-per-operation, implementato una sola volta in `BaseRepoHibernate`: apertura della sessione in try-with-resources, transazione esplicita, commit, e in caso di eccezione rollback prima di rilanciare; le operazioni di scrittura sono quindi atomiche: un salvataggio o riesce completamente o non lascia traccia. La SessionFactory è unica, creata lazy in modo thread-safe e chiusa ordinatamente all'uscita dall'applicazione.

# 5. Meccanismi per l'integrazione di nuove funzionalità

L'estendibilità del progetto è resa possibile dai meccanismi di struttura del codice del progetto descritti di seguito:

* Gerarchie astratte e polimorfismo: Le entità del gioco sono organizzate in gerarchie con una radice astratta AbstractNemico, AbstractOggetto con le basi intermedie AbstractConsumabile AbstractEquipaggiamento e AbstractGameEvent, e tutto il codice che li usa vi si riferisce esclusivamente su queste astrazioni. Ne consegue che i livelli intermedi sono predisposti proprio come punti di aggancio per comportamenti comuni a una categoria, per nuove sottoclassi da introdurre senza toccare le altre.

* Interfacce: Oltre alle gerarchie, il comportamento è descritto da interfacce essenziali: `IUsable` "può essere usato dal giocatore", `IHealable` "può essere curato", `IEntitaCombattimento` "ha statistiche che permettono il combattimento". Questo rende il comportamento un punto di estensione quanto i dati: ad esempio un nuovo consumabile può avere un effetto arbitrario semplicemente esprimendolo nell'implementazione di `usa`, e ogni meccanica che oggi ragiona per interfacce accoglierà in futuro qualunque classe la implementi.

* Enumerazioni: Il dominio chiuso del gioco è modellato da enumerazioni che concentrano in un punto solo sia il vocabolario del contesto a cui appartiene, sia soprattutto i dati: ad esempio ClassePersonaggio contiene le proprie costanti delle statistiche di base, così creazione del personaggio, progressione e combattimento sono già parametrici su di essa e una nuova classe giocabile è una costante in più; TipoEvento è il discriminante con cui i controller smistano la gestione degli eventi, rendendo esplicito il punto del codice in cui un nuovo tipo va agganciato; StatoGioco mette a disposizione il vocabolario dei macro-stati dell'applicazione per un'eventuale gestione centralizzata del flusso.

* Factory come unico punto di creazione: La centralizzazione della creazione delle entità di gioco attraverso le factory ha 2 effetti sull'estendibilità: un nuovo tipo di oggetto o nemico si registra in un punto solo, e da lì si collega automaticamente a tutti i contesti in cui viene richiamato. Inoltre le factory stesse stanno dietro interfacce (IFactoryNemico e IFactoryOggetto), quindi anche la logica di generazione nel suo insieme è sostituibile: se si volesse che nemici che scalino in modo diverso, basterebbe scrivere una nuova implementazione dell'interfaccia e configurarla in AppConfig al posto di quella standard, senza toccare nulla del resto del codice.

* Programmazione verso interfacce: Ogni service e ogni repository esiste in due forme, il contratto e l'implementazione. Tutte le dipendenze attraversano i contratti e vengono iniettate dall'esterno: l'unico luogo in cui le implementazioni concrete vengono istanziate e configurate è AppConfig, il composition root. È questo il meccanismo che rende ogni componente sostituibile o decorabile: un service di combattimento con colpi critici può avvolgere quello esistente, un repository alternativo può rimpiazzare quello Hibernate.

* Nuove interfacce grafiche e database: Model, service, factory e repository non contengono alcun import di JavaFX, tutta la logica di gioco è separata e quindi riusabile così com'è sotto qualunque presentazione. Una nuova interfaccia è interamente confinata nello strato controller/view, che parla con il resto del sistema solo attraverso i contratti IService. Allo stesso modo nessuna classe fuori dal package repository importa Hibernate: la tecnologia di persistenza è un dettaglio incapsulato dietro IRepository e i suoi derivati, e cambiarla non ha conseguenze nei layer superiori.

* Arcipelago esteso: Il mondo di gioco è descritto in un unico punto `AppConfig.costruisciMappa` come puro dato: questo che permette di ampliare l'arcipelago senza toccare alcuna regola, e poiché il formato di salvataggio persiste nomi anziché indici o riferimenti, anche i salvataggi esistenti restano compatibili con una mappa ampliata.

* Persistenza derivata: Il sistema di salvataggio è costruito attorno al principio di persistere il minimo stato da cui tutto il resto è derivabil, ciò è un meccanismo per l'introduzione nuove regole di progressione cambiando la sola funzione di derivazione al caricamento, senza migrare i dati salvati. Sul piano dello schema, la strategia `SINGLE_TABLE` per gli oggetti fa sì che un nuovo tipo di oggetto non richieda nuove tabelle ma solo un nuovo valore del discriminatore, e la generazione automatica dello schema assorbe le colonne aggiuntive delle nuove entità.

* Oggetti aperti per costruzione: DatiTurno è costruito con il pattern Builder, in cui tutti i campi oltre all'azione sono opzionali, così l'esito di un turno può arricchirsi di nuove informazioni (colpi critici, effetti di stato) senza rompere alcun chiamante esistente; il campo effettoSpeciale delle reliquie è un esempio da cui partire per implementare una nuova meccanica di gioco; RisultatoBattaglia ammette nuovi esiti aggiungendo un valore all'enumerazione e un factory method.