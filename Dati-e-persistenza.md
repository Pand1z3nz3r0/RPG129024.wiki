# Dati e persistenza

## Organizzazione dei dati in memoria

| Dato | Rappresentazione | Motivazione |
|---|---|---|
| Tipi di avventuriero e di mostro | Enum `TipoAvventuriero` e `TipoMostro` | Insieme fisso di valori, definito in un unico punto |
| Personaggi | Oggetti `Avventuriero` e `Mostro`, creati dai cataloghi | Ogni istanza ha il proprio stato (HP che cambiano) |
| Caverna | Matrice `TipoCasella[10][12]` | Tipo di ogni casella |
| Mostri sulla mappa | Matrice `Mostro[10][12]` (`null` = casella libera) | Accesso diretto alla casella dell'incontro |
| Posizione dell'avventuriero | Due interi (riga, colonna) | L'avventuriero è unico |
| Resoconti | Record immutabili (`EsitoTurno`, `Ricompensa`, `VoceDiario`) | Descrivono eventi già avvenuti e non devono cambiare |

## Dati persistenti: il diario delle avventure
Viene salvato il **diario delle avventure**: una voce per ogni partita conclusa.

| Campo | Contenuto |
|---|---|
| `nomeAvventuriero` | Nome scelto dal giocatore |
| `tipo` | Tipo di avventuriero |
| `nemiciSconfitti` | Numero di mostri sconfitti |
| `esito` | `COMPLETATA`, `SCONFITTA` o `ABBANDONATA` |

### Formato
File JSON, scritto e letto con la libreria **Gson**:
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
1. Quando la partita termina (porta attraversata, sconfitta o abbandono), il `Navigatore` crea la voce con `VoceDiario.daPartita(partita)`.
2. La voce viene passata a `DiarioRepository.salva(...)`; se il salvataggio non riesce, il giocatore viene avvisato senza interrompere il gioco.
3. La schermata del diario legge le voci con `DiarioRepository.caricaTutte()`.

## Garanzie
- **Indipendenza dalla tecnologia:** l'applicazione usa solo l'interfaccia `DiarioRepository`. L'implementazione `JsonDiarioRepository` può essere sostituita (ad esempio da un database) senza modificare il resto del codice.
- **Validità dei dati:** `VoceDiario` controlla i propri valori al momento della creazione; si possono registrare solo partite concluse.
- **Gestione degli errori:** gli errori di file o di formato sono segnalati con `PersistenzaException`, senza esporre dettagli dell'implementazione.
- **Chiusura delle risorse:** i file sono gestiti con *try-with-resources*.
- **Primo avvio:** se il file non esiste, il diario risulta vuoto.

## Nuova schermata
1. Creare in `view.pagine` una classe che implementi `Pagina`.
2. Aggiungere al `Navigatore` un metodo `vaiAllaPagina…` che la mostri.