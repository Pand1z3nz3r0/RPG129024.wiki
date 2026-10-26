# Dichiarazione di uso di strumenti di AI

## Strumenti utilizzati
- **Claude (Anthropic)**: usato in conversazione durante lo sviluppo, come supporto per la configurazione dell'ambiente, il confronto sulle scelte di progetto, la revisione del codice e la scrittura di parte del codice, della documentazione e della grafica.

## Ambiti di utilizzo

### 1. Configurazione dell'ambiente
- Creazione del progetto Gradle, configurazione del plugin JavaFX e disattivazione del configuration cache.
- Configurazione di JavaFX in IntelliJ.
- Aggiunta della libreria Gson tramite version catalog.
- Configurazione di Git, `.gitignore` e organizzazione della Wiki.

### 2. Confronto sulle scelte di progetto
- **Responsabilità delle classi:** quale classe gestisce le ricompense, separazione tra modello, persistenza e vista, applicazione dei principi SOLID.
- **Rappresentazione dei tipi di personaggio:** uso di cataloghi (`TipoAvventuriero`, `TipoMostro`) e della composizione per l'abilità, con passaggio previsto a sottoclassi quando i tipi avranno comportamenti propri.
- **Ricarica dell'abilità:** collocazione del contatore nella `Battaglia`.
- **Movimento sulla mappa:** rappresentazione delle direzioni come spostamenti di riga e colonna e orientamento degli indici nelle matrici.

### 3. Revisione del codice
Individuazione di errori e problemi di stile nelle prime versioni di `Personaggio`, `Avventuriero`, `TipoAvventuriero`, `Battaglia` e `Mappa` (assegnazioni mancanti, condizioni errate, incapsulamento, calcolo di cure e potenziamenti, gestione del contatore dell'abilità, controlli dei bordi).

### 4. Scrittura di codice
Versioni complete o corrette, a partire dalle scelte di progetto adottate, di:
- `model.personaggi`: `Personaggio`, `Avventuriero`, `TipoAvventuriero`, `TipoMostro`
- `model.abilita`: `Abilita` e metodo `usa` di `Furia` e `PallaDiFuoco`
- `model.gioco`: `Battaglia`, `EsitoTurno`, `Direzione`, `TipoCasella`, `EsitoMovimento`, `Mappa`, `Partita`, `Ricompensa`
- `persistence`: `VoceDiario`, `DiarioRepository`, `JsonDiarioRepository`, `PersistenzaException`

Il codice è stato letto, compreso e verificato prima dell'integrazione e, dove necessario, modificato.

### 5. Bilanciamento
Analisi dell'effetto cumulativo delle ricompense percentuali su 12 battaglie, con conseguente riduzione dei bonus e disposizione dei mostri per difficoltà crescente.

### 6. Documentazione e grafica
- Javadoc delle classi del modello.
- Bozze di README e Wiki, successivamente riviste.
- Sprite pixel-art di avventurieri e mostri e texture della caverna.

## Contributo dello studente
- Idea del gioco e ambientazione.
- Regole di gioco: tipi di avventuriero, abilità a ricarica, scelta tra attacco base e abilità, ricompense, porta chiusa, diario delle avventure.
- Decisioni di progetto: ogni proposta è stata valutata e accettata, modificata o scartata.
- Prime versioni di diverse classi del modello.
- Integrazione, compilazione, verifica e gestione del repository.

## Conclusione
Lo strumento è stato usato come supporto per configurare l'ambiente, confrontare le scelte di progetto, individuare errori e scrivere parte del modello, della persistenza, della documentazione e della grafica. Idea, regole del gioco e decisioni di progetto sono dello studente; ogni parte del codice è stata letta e compresa prima dell'integrazione.