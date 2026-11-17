# Dati e persistenza

## Organizzazione dei dati in memoria

| Dato | Rappresentazione | Motivazione |
|---|---|---|
| Tipi di avventuriero e di mostro | Enum `TipoAvventuriero` e `TipoMostro` | Insieme fisso di valori, definito in un unico punto |
| Abilità di un tipo | `List<Abilita>` non modificabile, nel catalogo | Un tipo può avere più abilità; la lista non può essere alterata dall'esterno |
| Personaggi | Oggetti `Avventuriero` e `Mostro`, creati dai cataloghi | Ogni istanza ha il proprio stato (HP che cambiano) |
| Ricarica delle abilità | `Map<Abilita, Integer>` nella `Battaglia` | Ogni abilità ha il proprio conteggio, che riparte in ogni scontro |
| Caverna | Matrice `TipoCasella[10][12]` | Tipo di ogni casella |
| Mostri sulla mappa | Matrice `Mostro[10][12]` (`null` = casella libera) | Accesso diretto alla casella dell'incontro |
| Posizione dell'avventuriero | Due interi (riga, colonna) | L'avventuriero è unico |
| Resoconti | Record immutabili (`EsitoTurno`, `Ricompensa`, `VoceDiario`) | Descrivono eventi già avvenuti e non devono cambiare |
| Testi lunghi | File `testi/guida.txt` e `testi/storia.txt` nelle risorse | Modificabili senza ricompilare la logica |

## Dati persistenti: il diario delle avventure
Viene salvato il **diario delle avventure**: una voce per ogni partita conclusa.

| Campo | Contenuto |
|---|---|
| `nomeAvventuriero` | Nome scelto dal giocatore |
| `tipo` | Tipo di avventuriero |
| `nemiciSconfitti` | Numero di mostri sconfitti |
| `esito` | `COMPLETATA`, `SCONFITTA` o `ABBANDONATA` |

### Formato
File JSON, scritto e letto con la libreria **Gson**, che gestisce direttamente i record e gli enum:
```json
[
  {
    "nomeAvventuriero": "Mario",
    "tipo": "BARBARO",
    "nemiciSconfitti": 7,
    "esito": "SCONFITTA"
  }
]
```

### Posizione
`<cartella utente>/.lumen/diario.json`

La cartella dell'utente è ottenuta con `System.getProperty("user.home")`, quindi il salvataggio funziona su qualunque sistema operativo e indipendentemente dalla cartella da cui viene avviato il gioco. La cartella `.lumen` viene creata se non esiste.

### Flusso
1. Quando la partita termina, il `Navigatore` crea la voce con `VoceDiario.daPartita(partita)`:
   - **sconfitta:** prima di mostrare la schermata di sconfitta;
   - **porta attraversata** o **abbandono:** in `chiudiPartita`, prima di tornare alla home.
2. La voce viene passata a `DiarioRepository.salva(...)`, che legge le voci esistenti, aggiunge la nuova e riscrive il file. Se il salvataggio non riesce, il giocatore viene avvisato con un messaggio e il gioco continua.
3. La schermata del diario legge le voci con `DiarioRepository.caricaTutte()` e le mostra dalla più recente.

## Garanzie
- **Indipendenza dalla tecnologia:** l'applicazione usa solo l'interfaccia `DiarioRepository`. L'implementazione `JsonDiarioRepository` è scelta solo in `LumenApp` e può essere sostituita (ad esempio da un database) senza modificare il resto del codice.
- **Validità dei dati:** `VoceDiario` controlla i propri valori nel costruttore compatto; si possono registrare solo partite concluse.
- **Gestione degli errori:** errori di file o di formato sono segnalati con `PersistenzaException`, senza esporre dettagli dell'implementazione; un diario illeggibile mostra un messaggio invece di bloccare il gioco.
- **Chiusura delle risorse:** i file sono gestiti con *try-with-resources*.
- **Primo avvio:** se il file non esiste, il diario risulta vuoto.
- **Posizione configurabile:** `JsonDiarioRepository` accetta anche un percorso nel costruttore, così si può usare un file diverso da quello predefinito.

## Limiti noti
- A ogni salvataggio il file viene letto e riscritto per intero: è semplice e adeguato a un diario di poche voci; con molti dati sarebbe meglio aggiungere in coda o usare un database.
- Lo stato di una partita in corso non viene salvato: la funzione **Continua partita** è prevista per le versioni future (vedi [[Come estendere]]).
