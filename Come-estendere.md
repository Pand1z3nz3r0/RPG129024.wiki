# Come estendere il progetto

Il progetto è una demo, ma è stato costruito pensando alle espansioni. Per ogni punto di estensione la pagina indica **cosa è già predisposto**, **cosa va aggiunto** e **cosa non cambia**.

## Riepilogo dei punti di estensione

| Espansione | Già predisposto | Da aggiungere | Non cambia |
|---|---|---|---|
| Nuovo attacco potenziato | `AttaccoPotenziato` parametrico | Una riga nel catalogo | Tutto il resto |
| Nuova abilità con effetto diverso | Interfaccia `Abilita` | Una classe che la implementa | `Battaglia`, vista |
| Più abilità per un tipo | Lista di abilità nel catalogo, ricarica per abilità, un bottone per abilità | Le abilità nel catalogo | `Battaglia`, vista |
| Nuovo tipo di avventuriero | Catalogo `TipoAvventuriero`, schermata di scelta generata dal catalogo | Una costante e lo sprite | Vista, battaglia, partita |
| Tipo con comportamento proprio (Tank) | Costante `TANK` non disponibile, `Personaggio` astratto | Una sottoclasse di `Avventuriero` | `Battaglia`, `Mappa`, `Partita` |
| Nuovo mostro | Catalogo `TipoMostro`, sprite cercati per nome | Una costante, lo sprite, la posizione | Battaglia, vista |
| Nuovi livelli e muri | `TipoCasella.MURO`, `muovi` già controlla le caselle non percorribili | Disposizioni diverse della mappa | Regole del movimento |
| Nuova azione in battaglia (pozione) | `concludiTurno` riusabile, `EsitoTurno` | Un metodo in `Battaglia` e un bottone | Contrattacco, fine scontro |
| Nuove regole di ricompensa | Costanti e `assegnaRicompensa` in `Partita` | La nuova regola | `Battaglia`, `Personaggio` |
| Nuovo sistema di salvataggio | Interfaccia `DiarioRepository` | Una nuova implementazione | Tutto tranne `LumenApp` |
| Continua partita | Schema repository della persistenza | Un repository per lo stato della partita | Modello |
| Nuova schermata | Interfaccia `Pagina`, `Navigatore` | Una classe `Pagina…` e un metodo nel navigatore | Le altre pagine |
| Nuova interfaccia (console, web) | Modello indipendente da JavaFX | La nuova interfaccia | Modello, persistenza |
| Altre lingue | Testi raccolti in `Narratore` e nei file di testo | Le traduzioni | Modello |

## Abilità

### Nuovo attacco potenziato
Basta aggiungere un'istanza di `AttaccoPotenziato` al tipo nel catalogo:
```java
new AttaccoPotenziato("Colpo di scudo", "Un colpo con lo scudo", 2, 1.5)
```
Il costruttore controlla che ricarica e moltiplicatore siano positivi.

### Abilità con un effetto diverso
1. Creare in `model.abilita` una classe che implementi `Abilita` (ad esempio `Cura` o `Stordimento`).
2. Definire nome, descrizione, ricarica ed effetto nel metodo `usa`, che restituisce i danni inflitti (0 se l'abilità non ne infligge).
3. Associarla a un tipo in `TipoAvventuriero`.

`Battaglia` usa le abilità solo attraverso l'interfaccia e ne gestisce la ricarica: non richiede modifiche. La pagina di battaglia crea il bottone automaticamente. Le abilità non devono avere stato che cambia durante il gioco, perché la stessa istanza è condivisa da tutti gli avventurieri del tipo.

### Più abilità per un tipo
`TipoAvventuriero` accetta un numero variabile di abilità:
```java
BARBARO("Barbaro", "...", 120, 14, true,
        new AttaccoPotenziato("Furia", "Colpo potente", 3, 2.0),
        new AttaccoPotenziato("Colpo rapido", "Un colpo veloce", 1, 1.3))
```
Ogni abilità avrà la sua ricarica e il suo bottone.

## Personaggi

### Nuovo tipo di avventuriero
Aggiungere una costante in `TipoAvventuriero` con nome, descrizione, HP, AD, disponibilità e abilità, e lo sprite `img/<nome della costante in minuscolo>.png`. La schermata di scelta legge l'elenco dal catalogo e mostra il nuovo tipo automaticamente. Con `disponibile = false` il tipo è visibile ma non selezionabile, come il Tank.

### Tipo con comportamento proprio (esempio: il Tank)
1. Creare una sottoclasse di `Avventuriero`, ad esempio `Tank`.
2. Ridefinire con `@Override` i metodi che cambiano comportamento, ad esempio `subisciDanno` per ridurre i danni con l'armatura.
3. Fare in modo che il catalogo crei la sottoclasse per quel tipo e renderlo disponibile.

Grazie al polimorfismo, `Battaglia`, `Mappa` e `Partita`, che lavorano con `Personaggio` e `Avventuriero`, funzionano senza modifiche.

### Nuovo mostro
1. Aggiungere una costante in `TipoMostro` con nome, HP e AD.
2. Aggiungere lo sprite `img/<nome in minuscolo>.png`: la vista lo trova dal nome del mostro.
3. Posizionarlo nella mappa.

## Mappa e livelli
La disposizione di caselle, mostri e porta è definita nel costruttore di `Mappa`; il metodo `muovi` non dipende dalla disposizione.
- **Muri e ostacoli:** `TipoCasella.MURO` esiste già e `muovi` blocca le caselle non percorribili. Nuovi tipi di casella (trappole, acqua) si aggiungono in `TipoCasella`.
- **Più livelli:** l'evoluzione prevista è creare mappe con disposizioni diverse (ad esempio lette da file o prodotte da una fabbrica di livelli) e passarle a `Partita` dal costruttore, invece di crearle al suo interno.
- **Raggio della lanterna:** è solo grafico, in `PaginaMappa`.

## Battaglia

### Nuova azione (esempio: la pozione)
Le azioni sono metodi di `Battaglia` (`attaccoBase`, `usaAbilita`). Una nuova azione si aggiunge con un nuovo metodo che, dopo il proprio effetto, chiama `concludiTurno` per il contrattacco e l'`EsitoTurno`. Nella vista si aggiunge il bottone corrispondente.
Con molte azioni, l'evoluzione prevista è un'interfaccia `Azione` con un'implementazione per ognuna, così `Battaglia` non dovrebbe crescere a ogni nuova azione.

### Nuove regole di ricompensa
Le percentuali sono costanti in `Partita` (`BONUS_HP`, `BONUS_AD`, `CURA_VITTORIA`); regole diverse (ad esempio ricompense diverse per mostro) si applicano modificando `assegnaRicompensa`, senza toccare `Battaglia` né `Personaggio`.

## Persistenza

### Nuovo sistema di salvataggio
Creare una classe che implementi `DiarioRepository` (ad esempio su database) e usarla al posto di `JsonDiarioRepository` in `LumenApp`. Il resto dell'applicazione non cambia.

### Continua partita
Seguendo lo stesso schema: un'interfaccia per salvare e caricare lo stato di una partita, un'implementazione su file e un bottone nella home.

## Vista

### Nuova schermata
1. Creare in `view.pagine` una classe che implementi `Pagina`, costruendo il contenuto nel costruttore.
2. Aggiungere al `Navigatore` un metodo `vaiAllaPagina…` che la crei e la mostri.
3. Se deve ricevere i tasti, ridefinire `mostrata()` per prendere il focus.

### Nuova interfaccia
Il modello non dipende da JavaFX: un'interfaccia diversa (web, mobile, console) può usare direttamente `Partita`, `Mappa` e `Battaglia`, inoltrando le azioni del giocatore e mostrando i dati restituiti.

### Altre lingue
I messaggi del gioco sono raccolti in `Narratore`, i testi lunghi in `resources/testi`. Per più lingue si possono spostare in file di traduzione; le descrizioni dei tipi, oggi nel catalogo, andrebbero spostate nella vista.
