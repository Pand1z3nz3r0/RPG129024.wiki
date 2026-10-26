# Classi e interfacce

## `model.personaggi`

| Tipo | Nome | Responsabilità |
|---|---|---|
| Classe astratta | `Personaggio` | Nome, HP attuali e massimi, AD. Metodi `attacca`, `subisciDanno`, `cura`, `potenzia`, `isVivo`. Gli HP restano sempre tra 0 e il massimo |
| Classe | `Avventuriero` | Personaggio del giocatore. Ricava statistiche iniziali e abilità dal proprio tipo; il nome deve avere da 3 a 15 caratteri |
| Classe | `Mostro` | Nemico. Comportamento ereditato da `Personaggio` |
| Enum | `TipoAvventuriero` | Catalogo dei tipi di avventuriero (Barbaro, Mago, Tank non disponibile): nome, descrizione, statistiche, abilità. `creaAvventuriero` crea un nuovo avventuriero |
| Enum | `TipoMostro` | Catalogo dei mostri (Bandito, Zombie, Scheletro). `creaMostro` crea una nuova istanza |

## `model.abilita`

| Tipo | Nome | Responsabilità |
|---|---|---|
| Interfaccia | `Abilita` | Contratto di un'abilità speciale: nome, descrizione, ricarica, effetto (`usa`, che restituisce i danni inflitti) |
| Classe | `Furia` | Infligge il doppio dell'AD; ricarica 3 |
| Classe | `PallaDiFuoco` | Infligge 2,5 volte l'AD; ricarica 4 |

## `model.gioco`

| Tipo | Nome | Responsabilità |
|---|---|---|
| Classe | `Battaglia` | Scontro a turni tra avventuriero e mostro: `attaccoBase`, `usaAbilita`, disponibilità dell'abilità, fine dello scontro e vincitore |
| Record | `EsitoTurno` | Resoconto di un turno: numero, uso dell'abilità, danni inflitti e subiti |
| Classe | `Mappa` | Caverna 10 × 12: tipo di ogni casella, posizione dell'avventuriero e dei mostri, numero di mostri rimasti. `muovi` restituisce l'esito del movimento |
| Enum | `Direzione` | Su, giù, sinistra, destra, ciascuna con il proprio spostamento di riga e colonna |
| Enum | `TipoCasella` | Pavimento, muro, porta |
| Enum | `EsitoMovimento` | Mosso, bloccato, porta chiusa, incontro con un mostro, porta |
| Classe | `Partita` | Collega mappa e battaglia: avvia gli scontri, assegna le ricompense, rimuove i mostri sconfitti, stabilisce la fine della partita |
| Record | `Ricompensa` | Bonus agli HP massimi e all'AD, HP recuperati dopo una vittoria |
| Enum | `EsitoPartita` | Completata, sconfitta, abbandonata |

## `persistence`

| Tipo | Nome | Responsabilità |
|---|---|---|
| Record | `VoceDiario` | Riassunto di una partita conclusa; `daPartita` la crea da una `Partita` finita |
| Interfaccia | `DiarioRepository` | Salvataggio e lettura delle voci del diario |
| Classe | `JsonDiarioRepository` | Implementazione su file JSON nella cartella dell'utente |
| Classe | `PersistenzaException` | Errore di salvataggio o lettura, indipendente dalla tecnologia usata |

## Relazioni principali

```
Personaggio (abstract)
 ├── Avventuriero ──► TipoAvventuriero ──► «interface» Abilita
 └── Mostro                                   ├── Furia
                                              └── PallaDiFuoco
Partita ──► Mappa ──► Mostro
        ──► Battaglia ──► Avventuriero, Mostro ──produce──► EsitoTurno
        ──produce──► Ricompensa, EsitoPartita

«interface» DiarioRepository ◄── JsonDiarioRepository
VoceDiario ◄──crea da── Partita
```