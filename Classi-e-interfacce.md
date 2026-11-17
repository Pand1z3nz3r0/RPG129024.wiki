# Classi e interfacce

Package radice: `it.unicam.cs.mpgc.rpg129024`. Le responsabilità sono spiegate in [[Responsabilità]], le motivazioni in [[Scelte di progetto]].

## `model.personaggi`

| Tipo | Nome | Descrizione |
|---|---|---|
| Classe astratta | `Personaggio` | Nome, HP attuali e massimi, AD. Metodi `attacca`, `subisciDanno`, `cura`, `potenzia`, `isVivo`. Gli HP restano sempre tra 0 e il massimo |
| Classe | `Avventuriero` | Personaggio del giocatore. Ricava statistiche iniziali e abilità dal proprio tipo; `isNomeValido` stabilisce se un nome ha da 3 a 15 caratteri |
| Classe | `Mostro` | Nemico. Comportamento ereditato da `Personaggio` |
| Enum | `TipoAvventuriero` | Catalogo dei tipi (Barbaro, Mago, Tank non disponibile): nome, descrizione, statistiche, disponibilità e lista di abilità. `creaAvventuriero` crea un nuovo avventuriero |
| Enum | `TipoMostro` | Catalogo dei mostri (Bandito, Zombie, Scheletro). `creaMostro` crea una nuova istanza |

## `model.abilita`

| Tipo | Nome | Descrizione |
|---|---|---|
| Interfaccia | `Abilita` | Contratto di un'abilità speciale: nome, descrizione, ricarica, effetto (`usa`, che restituisce i danni inflitti) |
| Classe | `AttaccoPotenziato` | Infligge danni pari all'AD moltiplicato per un valore fisso. Nel catalogo: **Furia** (×2, ricarica 3) e **Palla di fuoco** (×2,5, ricarica 4) |

## `model.gioco`

| Tipo | Nome | Descrizione |
|---|---|---|
| Classe | `Battaglia` | Scontro a turni: `attaccoBase`, `usaAbilita(abilita)`, ricarica di ogni abilità, contrattacco, fine dello scontro e vincitore |
| Record | `EsitoTurno` | Resoconto di un turno: numero, abilità usata (`null` per l'attacco base, con `haUsatoAbilita`), danni inflitti e subiti |
| Classe | `Mappa` | Caverna 10 × 12: tipo di ogni casella, posizione dell'eroe e dei mostri, mostri rimasti. `muovi` restituisce l'esito del movimento |
| Enum | `Direzione` | Su, giù, sinistra, destra, ciascuna con il proprio spostamento di riga e colonna |
| Enum | `TipoCasella` | Pavimento, muro, porta; `isPercorribile` |
| Enum | `EsitoMovimento` | Mosso, bloccato, porta chiusa, incontro con un mostro, porta |
| Classe | `Partita` | Collega mappa e battaglia: avvia gli scontri, assegna le ricompense, rimuove i mostri sconfitti, stabilisce la fine della partita |
| Record | `Ricompensa` | Bonus agli HP massimi e all'AD, HP effettivamente recuperati |
| Enum | `EsitoPartita` | Completata, sconfitta, abbandonata |

## `persistence`

| Tipo | Nome | Descrizione |
|---|---|---|
| Record | `VoceDiario` | Riassunto di una partita conclusa; `daPartita` la crea da una `Partita` finita |
| Interfaccia | `DiarioRepository` | `salva` e `caricaTutte` |
| Classe | `JsonDiarioRepository` | Implementazione su file JSON con Gson, nella cartella dell'utente |
| Classe | `PersistenzaException` | Errore di salvataggio o lettura, indipendente dalla tecnologia usata |

## `view`

| Tipo | Nome | Descrizione |
|---|---|---|
| Interfaccia | `Pagina` | Contratto di una schermata: `getRadice` restituisce il contenuto, `mostrata` (default) viene chiamato quando diventa visibile |
| Classe | `Navigatore` | Mostra le schermate nell'unica scena con i metodi `vaiAllaPagina…`; `chiudiPartita` registra la partita nel diario e torna alla home |
| Classe di utilità | `Risorse` | Caricamento di immagini, sprite (`ritratto`), testi, font e foglio di stile |
| Classe di utilità | `Narratore` | Testi della battaglia, delle ricompense e degli esiti, costruiti dai dati del modello |
| Classe di utilità | `Dialoghi` | Finestre di messaggio (`messaggio`) e di conferma (`conferma`) |

Le classi di utilità sono `final`, con costruttore privato e soli metodi statici.

## `view.pagine`

| Nome | Schermata |
|---|---|
| `PaginaHome` | Schermata iniziale, scelta del nome con validazione in tempo reale |
| `PaginaGuida` | Regole del gioco, lette da `testi/guida.txt` |
| `PaginaScelta` | Scelta del tipo: una carta per ogni costante di `TipoAvventuriero` |
| `PaginaStoria` | Racconto iniziale, letto da `testi/storia.txt` |
| `PaginaMappa` | Caverna disegnata su `Canvas`, movimento da tastiera, luce attorno all'eroe |
| `PaginaBattaglia` | Battaglia a turni, con un bottone per ogni abilità; la classe interna `Scheda` mostra sprite, barra della vita e statistiche di un combattente |
| `PaginaVittoria` | Riepilogo di una battaglia vinta |
| `PaginaSconfitta` | Schermata di sconfitta, con la possibilità di riprovare |
| `PaginaDiario` | Elenco delle partite concluse, dalla più recente |

## Avvio

| Nome | Descrizione |
|---|---|
| `Launcher` | Punto di ingresso; avvia `LumenApp` |
| `LumenApp` | Crea la finestra (960 × 600), la scena e il navigatore con il diario JSON, e mostra la home |

## Relazioni principali

```
Personaggio (abstract)
 ├── Avventuriero ──► TipoAvventuriero ──► List<«interface» Abilita>
 └── Mostro           TipoMostro ──crea──► Mostro      ▲
                                                       └── AttaccoPotenziato

Partita ──► Mappa ──► Mostro[][], TipoCasella[][]
        ──► Battaglia ──► Avventuriero, Mostro, ricariche per abilità
        ──produce──► Ricompensa, EsitoPartita
Battaglia ──produce──► EsitoTurno          Mappa ──produce──► EsitoMovimento

«interface» DiarioRepository ◄── JsonDiarioRepository
VoceDiario ◄──crea da── Partita

LumenApp ──crea──► Navigatore ──mostra──► «interface» Pagina ◄── Pagina*
                   Navigatore ──usa──► DiarioRepository
Pagina* ──usano──► Risorse, Narratore, Dialoghi, modello
```
