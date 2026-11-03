# Dichiarazione di uso di strumenti di AI

## Strumenti utilizzati
- **Claude (Anthropic)**: usato in conversazione durante lo sviluppo, come supporto per la configurazione dell'ambiente, il confronto sulle scelte di progetto, la revisione del codice, della documentazione e della grafica. **GitHub Copilot**: usato durante lo sviluppo per una scrittura del codice più veloce e anche per il javadoc

## Ambiti di utilizzo


### 1. Confronto sulle scelte di progetto
- **Responsabilità delle classi:** quale classe gestisce le ricompense, separazione tra modello, persistenza e vista, applicazione dei principi SOLID.
- **Rappresentazione dei tipi di personaggio:** uso di cataloghi (`TipoAvventuriero`, `TipoMostro`) e della composizione per l'abilità, con passaggio previsto a sottoclassi quando i tipi avranno comportamenti propri.
- **Ricarica dell'abilità:** collocazione del contatore nella `Battaglia`.
- **Movimento sulla mappa:** rappresentazione delle direzioni come spostamenti di riga e colonna e orientamento degli indici nelle matrici.

### 2. Revisione del codice
Individuazione di errori e problemi di stile nelle prime versioni di `Personaggio`, `Avventuriero`, `TipoAvventuriero`, `Battaglia` e `Mappa` (assegnazioni mancanti, condizioni errate, incapsulamento, calcolo di cure e potenziamenti, gestione del contatore dell'abilità, controlli dei bordi).

### 3. Bilanciamento
Analisi dell'effetto cumulativo delle ricompense percentuali su 12 battaglie, con conseguente riduzione dei bonus e disposizione dei mostri per difficoltà crescente.

### 4. Documentazione e grafica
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
Lo strumento è stato usato come supporto per configurare l'ambiente, confrontare le scelte di progetto, individuare errori, scelte sulla persistenza, della documentazione e della grafica.