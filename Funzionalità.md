# Funzionalità

## Funzionalità della demo

### Creazione dell'avventuriero
- Scelta del nome, da 3 a 15 caratteri (spazi iniziali e finali esclusi).
- Scelta del tipo di avventuriero:

| Tipo | HP | AD | Abilità speciale |
|---|---|---|---|
| Barbaro | 120 | 14 | **Furia**: infligge 2 volte l'AD (ricarica: 3 attacchi base) |
| Mago | 90 | 18 | **Palla di fuoco**: infligge 2,5 volte l'AD (ricarica: 4 attacchi base) |
| Tank | ??? | ??? | *In arrivo*: visibile nella schermata di scelta, ma non selezionabile |

### Esplorazione
- Caverna di 10 × 12 caselle, interamente percorribile, esplorata casella per casella con le frecce o con W A S D.
- Il giocatore vede solo le caselle attorno all'avventuriero, illuminate dalla lanterna; il resto della caverna è al buio e i mostri si scoprono avvicinandosi.
- Partenza in basso a sinistra, porta in alto a destra, sempre appena visibile come meta.
- 12 mostri in posizioni fisse, di difficoltà crescente avvicinandosi alla porta:

| Mostro | HP | AD | Quantità |
|---|---|---|---|
| Bandito | 50 | 8 | 4 |
| Zombie | 70 | 10 | 4 |
| Scheletro | 90 | 12 | 4 |

- La porta resta chiusa finché tutti i mostri non sono stati sconfitti; avvicinandosi a una porta chiusa compare un messaggio con il numero di mostri rimasti.

### Battaglia
- Entrando nella casella di un mostro inizia una battaglia a turni.
- A ogni turno il giocatore sceglie tra:
  - **attacco base**, che infligge danni pari all'AD;
  - **abilità speciale**, disponibile dopo un numero di attacchi base pari alla sua ricarica. Una volta carica resta pronta finché il giocatore non decide di usarla; dopo l'uso torna scarica.
- Se sopravvive, il mostro contrattacca subito.
- Ogni turno viene descritto in un registro; le barre della vita mostrano gli HP di entrambi i combattenti.
- Un avventuriero può avere più abilità: per ognuna compare un bottone, con la propria ricarica.

### Progressione
Dopo ogni vittoria l'avventuriero ottiene:
- +4% degli HP massimi;
- +5% dell'AD;
- una cura pari al 25% dei nuovi HP massimi (senza superarli).

I valori sono arrotondati per eccesso, così anche i bonus piccoli valgono almeno 1.

### Fine della partita
- **Completata:** l'avventuriero attraversa la porta dopo aver sconfitto tutti i mostri.
- **Sconfitta:** l'avventuriero viene sconfitto in battaglia; si può riprovare con lo stesso nome e tipo.
- **Abbandonata:** il giocatore torna alla schermata iniziale durante la partita (con richiesta di conferma).

### Diario delle avventure
Ogni partita conclusa, in qualunque modo, viene registrata con nome, tipo di avventuriero, numero di nemici sconfitti ed esito. Il diario è salvato su file e consultabile dalla schermata iniziale, dalla partita più recente.

## Schermate e flusso

```
Home ──► Scelta ──► Storia ──► Mappa ◄──────────────┐
 │  │                           │  │                 │
 │  └─► Guida                   │  └─► Battaglia ──► Vittoria
 └────► Diario                  │          │
                                │          └──► Sconfitta ──► (Riprova) Mappa
                                └─► porta / HOME ──► Home        └─► Home
```

| Schermata | Contenuto |
|---|---|
| Home | Scelta del nome, accesso a guida e diario |
| Guida | Regole del gioco |
| Scelta | Una carta per ogni tipo di avventuriero, con statistiche e abilità |
| Storia | Racconto iniziale con nome e tipo dell'avventuriero |
| Mappa | Caverna buia illuminata attorno all'eroe, movimento con W A S D o frecce |
| Battaglia | Barre della vita, registro dei turni, attacco base e un bottone per ogni abilità |
| Vittoria | Potenziamenti ottenuti, statistiche aggiornate e mostri rimasti |
| Sconfitta | Riepilogo della partita e possibilità di riprovare |
| Diario | Partite concluse, dalla più recente |

## Stato dello sviluppo
La demo è completa: modello del gioco, persistenza del diario e interfaccia grafica JavaFX in stile pixel-art.

## Funzionalità previste per le versioni future
Ogni voce indica il punto del codice già predisposto; i dettagli sono in [[Come estendere]].

| Funzionalità | Punto di estensione |
|---|---|
| **Tank**, avventuriero con armatura che riduce i danni subiti | Sottoclasse di `Avventuriero` che ridefinisce `subisciDanno`; la costante `TANK` esiste già |
| **Nuove abilità** (cura, stordimento, danni nel tempo) | Nuove implementazioni di `Abilita`, associate ai tipi in `TipoAvventuriero` |
| **Pozione** curativa in battaglia | Nuova azione in `Battaglia`, che riusa la conclusione del turno |
| **Livelli successivi**, con nuove mappe e nuovi mostri | Disposizioni diverse di `Mappa`, nuove costanti in `TipoMostro`, `MURO` già previsto in `TipoCasella` |
| **Continua partita** | Nuovo repository per lo stato della partita, sul modello di `DiarioRepository` |
| Catalogo di avventurieri e mostri caricato da file | Lettura dei dati da file al posto delle costanti degli enum |
| Danni con variazione casuale e colpi critici | `Personaggio.attacca` e `AttaccoPotenziato.usa` |
| Supporto a più lingue | Testi già raccolti in `Narratore` e nei file in `resources/testi` |
