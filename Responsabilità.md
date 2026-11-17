# Responsabilità

## Organizzazione in aree

| Area | Package | Responsabilità | Dipende da |
|---|---|---|---|
| **Modello** | `model.personaggi`, `model.abilita`, `model.gioco` | Regole del gioco: personaggi, abilità, battaglia, mappa, partita | Nessun'altra area |
| **Persistenza** | `persistence` | Salvataggio e lettura del diario delle avventure | Modello |
| **Vista** | `view`, `view.pagine` | Interfaccia grafica: mostra lo stato del modello e inoltra le azioni del giocatore | Modello, persistenza (solo tramite interfaccia) |
| **Avvio** | radice del package | Crea finestra, scena, repository e navigatore | Tutte |

Al modello non importa nessuna classe di JavaFX, di Gson o del file system. Per questo:
- può essere usato da un'interfaccia diversa (console, web) senza modifiche;
- funziona anche senza avviare l'interfaccia grafica;
- un cambiamento nella grafica o nel formato di salvataggio non lo tocca.

## Single Responsibility: una responsabilità, un motivo per cambiare

Il principio di singola responsabilità dice che una classe dovrebbe avere **un solo motivo per cambiare**. La tabella indica, per ogni classe, cosa fa e quale tipo di modifica la costringerebbe a cambiare: se i motivi fossero due, la classe andrebbe divisa.

### Modello

| Classe | Responsabilità | Cambia solo se cambia… |
|---|---|---|
| `Personaggio` | Mantenere vita e attacco validi: HP sempre tra 0 e il massimo, valori mai negativi | il modo in cui vita, danni e cure funzionano per tutti i personaggi |
| `Avventuriero` | Rappresentare il personaggio del giocatore: nome valido, tipo, abilità | le regole proprie del giocatore (ad esempio la validità del nome) |
| `Mostro` | Rappresentare un nemico | il comportamento dei nemici |
| `TipoAvventuriero` | Catalogo dei tipi: statistiche iniziali, abilità, disponibilità | l'elenco o i valori dei tipi di avventuriero |
| `TipoMostro` | Catalogo dei mostri: nome e statistiche iniziali | l'elenco o i valori dei mostri |
| `Abilita` | Contratto di un'abilità speciale | cosa deve saper fare *ogni* abilità |
| `AttaccoPotenziato` | Effetto "danno = AD × moltiplicatore" | il calcolo di questo tipo di attacco |
| `Battaglia` | Svolgimento di uno scontro: turni, ricarica delle abilità, contrattacco, vincitore | le regole del combattimento |
| `Mappa` | Disposizione della caverna, posizione dell'eroe e dei mostri, esito di un movimento | le regole del movimento o la disposizione della caverna |
| `Partita` | Collegare esplorazione e combattimento: avviare le battaglie, assegnare le ricompense, stabilire la fine | le regole che legano le varie fasi del gioco |
| `Direzione`, `TipoCasella` | Vocabolario della mappa | i movimenti possibili o i tipi di casella |
| `EsitoTurno`, `EsitoMovimento`, `Ricompensa`, `EsitoPartita` | Descrivere un risultato, senza logica | le informazioni che il modello restituisce |

### Persistenza

| Classe | Responsabilità | Cambia solo se cambia… |
|---|---|---|
| `VoceDiario` | Riassunto valido di una partita conclusa | i dati da ricordare di una partita |
| `DiarioRepository` | Contratto di salvataggio e lettura del diario | le operazioni richieste sul diario |
| `JsonDiarioRepository` | Salvataggio su file JSON con Gson | il formato o la posizione del file |
| `PersistenzaException` | Segnalare un errore di salvataggio senza esporre la tecnologia | — |

### Vista

| Classe | Responsabilità | Cambia solo se cambia… |
|---|---|---|
| `Pagina` | Contratto di una schermata | ciò che il navigatore deve sapere di una schermata |
| `Navigatore` | Passare da una schermata all'altra; registrare nel diario le partite concluse | il flusso tra le schermate (vedi *Limiti noti*) |
| `Narratore` | Trasformare i dati del modello nei testi mostrati al giocatore | il testo o la lingua dei messaggi |
| `Risorse` | Caricare immagini, testi, font e foglio di stile | la posizione o il formato delle risorse |
| `Dialoghi` | Mostrare messaggi e richieste di conferma con lo stile del gioco | l'aspetto delle finestre di dialogo |
| `Pagina*` (una per schermata) | Costruire una schermata e inoltrare al modello le azioni del giocatore | l'aspetto o i controlli di quella schermata |

### Avvio

| Classe | Responsabilità |
|---|---|
| `Launcher` | Punto di ingresso del programma: avvia JavaFX (vedi [[Scelte di progetto]]) |
| `LumenApp` | Comporre l'applicazione: crea finestra e scena, sceglie l'implementazione del diario e mostra la home |

### Esempi di responsabilità separate
- **La battaglia non assegna ricompense.** Stabilisce solo il vincitore; i potenziamenti sono una regola della partita. Cambiare le percentuali o il tipo di ricompensa non tocca `Battaglia`.
- **Il modello non scrive frasi.** `Battaglia` restituisce un `EsitoTurno` con numeri; è `Narratore` a trasformarlo in "Turno 3 - Davide usa Furia!". Cambiare un testo non tocca il modello.
- **Le pagine non caricano file.** Tutte chiedono immagini e testi a `Risorse`; un errore nel percorso di una risorsa si corregge in un solo punto.
- **Le pagine non si conoscono.** Per cambiare schermata chiedono al `Navigatore`; una pagina può essere modificata o sostituita senza toccare le altre.
- **La regola sul nome è una sola.** `Avventuriero.isNomeValido` è usato sia dal costruttore sia dalla Home per attivare il bottone: la vista non ripete la regola, la chiede al modello.

## Principi SOLID

| Principio | Applicazione | Limiti noti |
|---|---|---|
| **S** – Single Responsibility | Ogni classe ha un solo motivo per cambiare (tabelle sopra) | `Navigatore` gestisce anche la registrazione nel diario; le descrizioni dei tipi sono nel modello e, per più lingue, andrebbero spostate nella vista |
| **O** – Open/Closed | Nuove abilità (anche più di una per tipo), nuovi tipi nel catalogo e nuovi repository si aggiungono senza modificare `Battaglia`, `Partita` o la vista; le carte della scelta e i bottoni delle abilità sono generati dai cataloghi | Un nuovo tipo richiede una costante nell'enum (modifica localizzata); una nuova azione di battaglia richiede un nuovo metodo; la disposizione della mappa è nel costruttore di `Mappa` |
| **L** – Liskov Substitution | `Avventuriero` e `Mostro` sono utilizzabili ovunque serva un `Personaggio`; ogni abilità rispetta il contratto di `Abilita`; ogni repository rispetta quello di `DiarioRepository` | — |
| **I** – Interface Segregation | `Abilita`, `DiarioRepository` e `Pagina` contengono solo i metodi necessari a tutte le implementazioni; `Pagina.mostrata` è un metodo `default`, quindi le pagine che non ne hanno bisogno non lo implementano | — |
| **D** – Dependency Inversion | `Battaglia` dipende da `Abilita`, non dalle sue implementazioni; vista e navigatore dipendono da `DiarioRepository`, e l'implementazione JSON è scelta solo in `LumenApp` | `Partita` crea direttamente la propria `Mappa`: per più livelli la mappa andrà passata dall'esterno |

## Limiti noti
Sono scelte consapevoli, adeguate alla dimensione della demo, con l'evoluzione prevista:

| Limite | Motivo | Evoluzione |
|---|---|---|
| `Navigatore` registra anche le partite nel diario | È il punto in cui ogni partita conclusa passa sempre, qualunque sia l'esito | Una classe dedicata (ad esempio un servizio del diario) chiamata dal navigatore |
| Le pagine fanno anche da controller, chiamando direttamente il modello | Con poche azioni per schermata, un livello di controller separato aggiungerebbe classi senza benefici | Controller dedicati se le schermate diventassero più complesse |
| `Partita` crea la `Mappa` | Nella demo esiste una sola caverna | Costruttore che riceve la mappa, per livelli diversi |
| La disposizione della caverna è scritta nel costruttore di `Mappa` | Una sola mappa | Mappe caricate da file o create da una fabbrica di livelli |
