# Dichiarazione di uso di strumenti di AI

## Strumenti utilizzati
- **Claude (Anthropic)**: usato in conversazione durante lo sviluppo, come supporto per la configurazione dell'ambiente, il confronto sulle scelte di progetto, la revisione del codice, della documentazione e della grafica.

## In cosa mi ha aiutato

### 1. Configurazione dell'ambiente e degli strumenti
- **Gradle:** creazione del progetto con `gradle init`, configurazione del plugin JavaFX e disattivazione del configuration cache (incompatibile con il plugin) in `gradle.properties`.
- **JavaFX in IntelliJ:** configurazione delle VM options e scelta della SDK corretta per Apple Silicon.
- **Gson:** aggiunta della dipendenza tramite il version catalog (`libs.versions.toml`).
- **Git e GitHub:** `.gitignore`, autenticazione, organizzazione dei commit e della Wiki.

### 2. Confronto sulle idee di progetto
- **Responsabilità delle classi:** discussione su chi debba gestire le ricompense, sulla separazione tra modello, persistenza e vista, e sui principi SOLID.
- **Ereditarietà:** rendere l'abilità un attributo dell'avventuriero; decisione di non creare sottoclassi `Barbaro`/`Mago` ma di usare il catalogo `TipoAvventuriero`(in un.
- **Mostri come istanze:** Bandito, Zombie e Scheletro come istanze di `Mostro` create da `TipoMostro`.
- **Contatore dell'abilità nella battaglia:** scelta mia, poi formalizzata in `Battaglia`.
- **Movimento sulla mappa:** l'idea di sommare uno spostamento per ogni direzione è mia; lo strumento mi ha segnalato l'inversione dell'asse verticale nelle matrici e proposto l'enum `Direzione`.

### 3. Revisione del codice
Revisione delle mie prime versioni di `Personaggio`, `Avventuriero`, `TipoAvventuriero`, `Battaglia` e `Mappa`, con individuazione di errori, tra cui:
- costruttore che non assegnava HP e AD, condizioni con `&&`/`||` errate, campi pubblici e setter;
- cura limitata agli HP attuali invece che ai massimi, potenziamento applicato agli HP attuali;
- contatore dell'abilità come variabile locale, danno applicato due volte, contrattacco di un mostro già sconfitto;
- pavimento e buio invertiti nella mappa, controlli dei bordi con coordinate fisse.

### 4. Scrittura di codice
A partire dalle scelte concordate, lo strumento ha scritto le versioni complete o corrette di:
- `model.personaggi`: `Personaggio`, `Avventuriero`, `TipoAvventuriero`, `TipoMostro`
- `model.abilita`: interfaccia `Abilita` e metodo `usa` di `Furia` e `PallaDiFuoco`
- `model.gioco`: `Battaglia`, `EsitoTurno`, `Direzione`, `TipoCasella`, `EsitoMovimento`, `Mappa`, `Partita`, `Ricompensa`
- `persistence`: `VoceDiario`, `DiarioRepository`, `JsonDiarioRepository`, `PersistenzaException`

Il codice è stato letto, compreso e verificato da me prima dell'integrazione e, dove necessario, modificato.

### 5. Bilanciamento
- Calcolo dell'effetto cumulativo delle ricompense percentuali con 12 mostri, che ha portato a ridurle (+4% HP massimi, +5% AD) e a disporre i mostri per difficoltà crescente verso la porta.

### 6. Documentazione e grafica
- **Javadoc** delle classi del modello.
- **Bozze** del README e delle pagine della Wiki, poi riviste da me.
- **Sprite pixel-art** di avventurieri e mostri e **texture** della caverna.

## Contributo personale
- **Idea del gioco e ambientazione:** Lumen, Roccafiorita, Morvath, la principessa Elyra, la caverna buia con la luce attorno all'eroe.
- **Regole di gioco:** tipi di avventuriero, abilità a ricarica, scelta tra attacco base e abilità, ricompense, porta chiusa finché ci sono mostri, diario delle avventure.
- **Decisioni di progetto:** ogni proposta dello strumento è stata discussa e accettata, modificata o scartata da me.
- **Prime versioni** di diverse classi del modello.
- **Integrazione e verifica:** compilazione, risoluzione degli errori, organizzazione dei package e gestione del repository.

## Conclusione
Claude è stato uno strumento di supporto costante: per configurare l'ambiente, confrontarmi sulle scelte, individuare errori nel mio codice e scrivere parte del modello e della persistenza. Le idee, le regole del gioco e le decisioni di progetto sono mie, e ogni parte del codice è stata letta e compresa prima di essere integrata.