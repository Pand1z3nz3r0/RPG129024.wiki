# Funzionalità

## Funzionalità della demo

### Creazione dell'avventuriero
- Scelta del nome (da 3 a 15 caratteri).
- Scelta del tipo di avventuriero:

| Tipo | HP | AD | Abilità speciale |
|---|---|---|---|
| Barbaro | 120 | 14 | **Furia**: infligge il doppio dei danni (ricarica: 3 attacchi base) |
| Mago | 90 | 18 | **Palla di fuoco**: infligge 2,5 volte i danni (ricarica: 4 attacchi base) |
| Tank | ??? | ??? | *In arrivo* |

### Esplorazione
- Caverna di 10 × 12 caselle, interamente percorribile, esplorata casella per casella con le frecce o con WASD.
- Il giocatore vede solo l'area illuminata attorno all'avventuriero; il resto della caverna è al buio.
- Partenza in basso a sinistra, porta in alto a destra.
- 12 mostri in posizioni fisse, di difficoltà crescente avvicinandosi alla porta:

| Mostro | HP | AD | Quantità |
|---|---|---|---|
| Bandito | 50 | 8 | 4 |
| Zombie | 70 | 10 | 4 |
| Scheletro | 90 | 12 | 4 |

- La porta resta chiusa finché tutti i mostri non sono stati sconfitti.

### Battaglia
- Entrando nella casella di un mostro inizia una battaglia a turni.
- A ogni turno il giocatore sceglie tra:
  - **attacco base**, che infligge danni pari all'AD;
  - **abilità speciale**, disponibile dopo un numero di attacchi base pari alla sua ricarica e utilizzabile nel momento preferito.
- Se sopravvive, il mostro contrattacca subito.

### Progressione
Dopo ogni vittoria l'avventuriero ottiene:
- +4% degli HP massimi;
- +5% dell'AD;
- una cura pari al 25% dei nuovi HP massimi.

I valori sono arrotondati per eccesso.

### Fine della partita
- **Completata:** l'avventuriero attraversa la porta dopo aver sconfitto tutti i mostri.
- **Sconfitta:** l'avventuriero viene sconfitto in battaglia.
- **Abbandonata:** il giocatore torna alla schermata iniziale durante la partita.

### Diario delle avventure
Ogni partita conclusa viene registrata con nome, tipo di avventuriero, numero di nemici sconfitti ed esito. Il diario è salvato su file e consultabile dalla schermata iniziale.

## Schermate
| Schermata | Contenuto |
|---|---|
| Home | Scelta del nome, accesso a guida e diario |
| Guida | Regole del gioco |
| Scelta | Carte dei tipi di avventuriero con statistiche e abilità |
| Storia | Racconto iniziale con nome e tipo dell'avventuriero |
| Mappa | Caverna buia illuminata attorno all'eroe, movimento con WASD o frecce |
| Battaglia | Barre della vita, registro dei turni, attacco base e abilità |
| Vittoria | Potenziamenti ottenuti e mostri rimasti |
| Sconfitta | Riepilogo e possibilità di riprovare con lo stesso avventuriero |
| Diario | Partite concluse, dalla più recente |

## Stato dello sviluppo
La demo è completa: modello, persistenza del diario e interfaccia grafica JavaFX in stile pixel-art.

## Funzionalità previste per le versioni future
- **Tank:** nuovo tipo di avventuriero con armatura che riduce i danni subiti.
- **Pozione** curativa utilizzabile in battaglia.
- **Livelli successivi**, con nuove mappe e nuovi tipi di mostro.
- **Continua partita:** salvataggio e ripresa di una partita in corso.
- Catalogo di avventurieri e mostri caricato da file.
- Danni con variazione casuale e colpi critici.
- Interfaccia ridimensionabile e supporto a più lingue.