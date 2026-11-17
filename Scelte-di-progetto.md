# Scelte di progetto

Questa pagina raccoglie le decisioni prese durante lo sviluppo, con il problema che le ha motivate e le alternative scartate.

## Modello

### Tipi di personaggio come cataloghi (enum) e non come sottoclassi
**Problema.** Barbaro e Mago differiscono solo per statistiche e abilità: nessuno dei due ha un comportamento proprio.
**Scelta.** I tipi sono costanti degli enum `TipoAvventuriero` e `TipoMostro`, che creano le istanze (`creaAvventuriero`, `creaMostro`). L'abilità è un attributo del tipo (**composizione**).
**Alternativa scartata.** Sottoclassi `Barbaro` e `Mago` vuote, che avrebbero moltiplicato le classi senza aggiungere comportamento.
**Evoluzione.** Quando un tipo avrà un comportamento proprio (il Tank con l'armatura), diventerà una sottoclasse di `Avventuriero`; il resto del codice lavora con `Personaggio` e `Avventuriero` e non cambia.

### Abilità come interfaccia, con una classe parametrica
**Problema.** Furia e Palla di fuoco facevano la stessa cosa, con un moltiplicatore diverso: due classi con codice duplicato.
**Scelta.** Un'unica classe `AttaccoPotenziato`, configurata nel catalogo con nome, descrizione, ricarica e moltiplicatore. L'interfaccia `Abilita` resta il contratto per abilità con un effetto **diverso** (cura, stordimento…), che saranno nuove classi.
**Beneficio.** Un nuovo attacco potenziato è una riga nel catalogo; un nuovo effetto è una nuova classe; `Battaglia` non cambia in nessuno dei due casi.

### Più abilità per avventuriero
Il catalogo associa a ogni tipo una lista di abilità (`List<Abilita>`, non modificabile). `Battaglia` tiene una ricarica separata per ogni abilità e la pagina di battaglia crea un bottone per ognuna. La demo usa una sola abilità per tipo, ma aggiungerne altre non richiede modifiche al codice.

### Ricarica gestita dalla battaglia, abilità senza stato
**Problema.** Il conteggio degli attacchi deve ripartire da zero in ogni scontro.
**Scelta.** Il conteggio è uno stato della `Battaglia` (una mappa abilità → attacchi mancanti). Le abilità non hanno stato che cambia durante il gioco, quindi la stessa istanza può essere condivisa da tutti gli avventurieri dello stesso tipo.
**Controllo.** Usare un'abilità non pronta, o che l'avventuriero non possiede, è segnalato con un'eccezione.

### Ricompense gestite dalla partita
Inizialmente le ricompense erano nella `Battaglia`; sono state spostate in `Partita`, perché la battaglia deve stabilire solo *chi vince*, mentre *cosa succede dopo* è una regola della partita. La cura è calcolata sugli HP massimi già aumentati, e la `Ricompensa` riporta gli HP effettivamente recuperati (che possono essere meno della cura, se l'eroe era quasi in piena salute).

### Il modello restituisce dati, non testi
`Battaglia`, `Mappa` e `Partita` restituiscono record ed enum (`EsitoTurno`, `EsitoMovimento`, `Ricompensa`, `EsitoPartita`). Le frasi sono costruite nella vista da `Narratore`. Così il modello non dipende dalla lingua né dal modo in cui l'informazione viene mostrata.

### Stato protetto, nessun setter
Lo stato di un personaggio cambia solo attraverso azioni di gioco: `subisciDanno`, `cura`, `potenzia`, `attacca`. Ognuna mantiene gli invarianti: gli HP non scendono sotto zero, la cura non supera il massimo, `potenzia` aumenta gli HP **massimi** e non quelli attuali. Le azioni non consentite nello stato corrente (muoversi durante una battaglia, agire a partita finita, usare un'abilità non pronta) lanciano `IllegalStateException`; i valori non validi lanciano `IllegalArgumentException`.

### Mappa: due matrici e la posizione dell'eroe
- `TipoCasella[][]` descrive la caverna, `Mostro[][]` i nemici (`null` = casella libera).
- L'eroe non è nella matrice: è unico, e la sua posizione è data da due interi. Così eroe e mostro possono trovarsi nella stessa casella al momento dell'incontro.
- `Direzione` associa a ogni direzione lo spostamento di riga e colonna: il movimento è una somma, senza `if` per ogni direzione. La riga 0 è quella in alto, quindi "su" diminuisce la riga.
- `muovi` restituisce un `EsitoMovimento`, che distingue anche la **porta chiusa** (l'eroe resta fermo) dalla porta attraversata.
- `MURO` è già previsto in `TipoCasella`, anche se la caverna della demo è tutta percorribile.

### Il buio è solo grafica
La visibilità limitata non è una regola del modello, che conosce sempre la posizione di tutto: è un effetto disegnato dalla vista. Cambiare il raggio della lanterna non tocca il modello.

### Bilanciamento
Con 12 mostri e ricompense in percentuale, l'effetto è cumulativo: le prime percentuali provate rendevano l'eroe troppo forte. I bonus sono stati ridotti a +4% HP massimi e +5% AD, e i mostri sono disposti per difficoltà crescente verso la porta, così il giocatore che affronta prima i più deboli arriva preparato agli scheletri.

## Persistenza

### Repository dietro un'interfaccia
Il resto dell'applicazione conosce solo `DiarioRepository`; l'implementazione JSON è scelta in un solo punto (`LumenApp`). Gli errori sono segnalati con `PersistenzaException`, un'eccezione non controllata che non espone `IOException` né classi di Gson.

### Cosa si salva
Solo il **diario** delle partite concluse, non lo stato di una partita in corso: è l'informazione utile da conservare per la demo e ha un formato semplice. La voce si crea con `VoceDiario.daPartita`, che accetta solo partite concluse.

### Dove si salva
In `<cartella utente>/.lumen/diario.json`, ottenuta da `user.home`: funziona su qualunque sistema operativo e indipendentemente dalla cartella da cui si avvia il gioco.

## Vista

### Una sola scena e un navigatore
La finestra ha un'unica `Scene`; per cambiare schermata il `Navigatore` sostituisce la radice con `setRoot`. Ogni pagina riceve il navigatore nel costruttore e gli chiede di spostarsi: le pagine non si conoscono tra loro. Il navigatore è anche il punto in cui le pagine ricevono i dati di cui hanno bisogno (nome, avventuriero, partita, diario).

### Interfaccia `Pagina` con metodo `default`
`mostrata()` viene chiamato dopo che la pagina è visibile. Serve alla mappa per prendere il focus e ricevere i tasti; le altre pagine non devono implementarlo.

### Schermate generate dai cataloghi
La pagina di scelta crea una carta per ogni costante di `TipoAvventuriero`, e la pagina di battaglia un bottone per ogni abilità. Un nuovo tipo o una nuova abilità compaiono senza modificare la vista.

### Mappa su `Canvas`
La caverna è disegnata casella per casella su un `Canvas`: pavimento, porta, mostri, eroe e infine il buio. I tasti sono intercettati con un filtro sulla radice, così le frecce muovono l'eroe invece di spostare il focus tra i bottoni.

### Pixel-art nitida
Le immagini sono caricate con lo smoothing disattivato e ridimensionate per multipli interi della loro griglia: le caselle sono da 48 px (16 × 3) e gli sprite da 16 px di base vengono mostrati a 48, 96 o 144 px. Così i pixel restano quadrati e nitidi.

### Risorse centralizzate
Tutti i percorsi passano da `Risorse`, che segnala con un messaggio chiaro una risorsa mancante. Gli sprite si trovano dal nome del tipo (`barbaro.png`, `zombie.png`): un nuovo mostro richiede solo l'immagine con il nome giusto. I testi lunghi (guida e storia) sono file in `resources/testi`, modificabili senza toccare il codice; la storia usa i segnaposto `{nome}` e `{tipo}`.

## Avvio e build

### `Launcher` separato da `LumenApp`
Se la classe principale estende `Application`, Java richiede JavaFX configurato come modulo e senza di esso segnala *"JavaFX runtime components are missing"*. `Launcher` non estende `Application` e si limita a chiamare `Application.launch(LumenApp.class)`: così il gioco si avvia sia con `./gradlew run` sia da IntelliJ.

### Gradle
- Plugin `org.openjfx.javafxplugin` per le dipendenze di JavaFX, con il solo modulo `javafx.controls`.
- Toolchain Java 25, scaricata automaticamente da Gradle se manca.
- Gson aggiunto tramite il version catalog (`gradle/libs.versions.toml`).
- `org.gradle.configuration-cache=false` in `gradle.properties`, perché il plugin JavaFX non è compatibile con il configuration cache.
