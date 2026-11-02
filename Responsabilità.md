# Responsabilità

## Organizzazione in aree

| Area | Package | Responsabilità |
|---|---|---|
| **Modello** | `model` | Regole del gioco. Non dipende né dall'interfaccia grafica né dalla persistenza |
| **Persistenza** | `persistence` | Salvataggio e lettura del diario delle avventure |
| **Vista** | `view` | Interfaccia grafica: mostra lo stato del modello e inoltra le azioni del giocatore |

```
view  ──usa──►  model
view  ──usa──►  persistence  ──usa──►  model
```

Il modello non conosce né la vista né la persistenza: può essere usato da interfacce diverse (desktop, web, console) e verificato senza interfaccia grafica.

## Responsabilità individuate

| Responsabilità | Classe |
|---|---|
| Gestire vita e attacco di un personaggio, mantenendo gli HP tra 0 e il massimo | `Personaggio` |
| Definire i tipi di avventuriero e di mostro e i loro valori iniziali | `TipoAvventuriero`, `TipoMostro` |
| Applicare l'effetto di un'abilità speciale | Implementazioni di `Abilita` |
| Gestire uno scontro: turni, disponibilità dell'abilità, contrattacco, vincitore | `Battaglia` |
| Descrivere l'esito di un turno | `EsitoTurno` |
| Conoscere la disposizione della caverna, la posizione dell'avventuriero e dei mostri, e stabilire l'esito di un movimento | `Mappa` |
| Collegare esplorazione e combattimento, assegnare le ricompense, stabilire la fine della partita | `Partita` |
| Riassumere una partita conclusa | `VoceDiario` |
| Salvare e leggere il diario | `DiarioRepository` e le sue implementazioni |
| Passare da una schermata all'altra e registrare le partite concluse nel diario | `Navigatore` |
| Costruire una schermata e inoltrare al modello le azioni del giocatore | Classi `Pagina*` |
| Trasformare i dati restituiti dal modello in testi | `Narratore` |
| Caricare immagini, testi, font e foglio di stile | `Risorse` |
| Mostrare messaggi e richieste di conferma | `Dialoghi` |

## Scelte di progetto

- **Separazione tra modello e vista.** Il modello restituisce dati (`EsitoTurno`, `EsitoMovimento`, `Ricompensa`) e non testi: le frasi mostrate al giocatore sono costruite dalla vista. Anche il buio della caverna è un effetto esclusivamente grafico.

- **Tipi di avventuriero e di mostro.** Nella versione attuale i tipi differiscono solo per statistiche e abilità, quindi sono definiti negli enum `TipoAvventuriero` e `TipoMostro`, e l'abilità è un attributo dell'avventuriero (composizione). In questo modo si evitano sottoclassi prive di comportamento proprio. Con l'espansione del gioco, i tipi con un comportamento specifico (ad esempio il Tank con l'armatura) diventeranno sottoclassi di `Avventuriero` o di `Mostro`; `Battaglia`, `Mappa` e `Partita` non richiederanno modifiche, perché lavorano con le classi base.

- **Ricarica dell'abilità gestita dalla battaglia.** Ogni scontro riparte da zero, quindi il conteggio degli attacchi è uno stato della battaglia. Le abilità non hanno stato e la stessa istanza può essere condivisa da più avventurieri.

- **Ricompense gestite dalla partita.** La battaglia stabilisce solo il vincitore; le conseguenze della vittoria sono regole della partita. Le regole delle ricompense possono quindi cambiare senza modificare la battaglia.

- **Avventuriero separato dalla matrice dei mostri.** L'avventuriero è uno solo, quindi la mappa ne memorizza la posizione con due coordinate; i mostri sono memorizzati in una matrice dedicata. In questo modo avventuriero e mostro possono trovarsi nella stessa casella al momento dell'incontro.

- **Persistenza dietro un'interfaccia.** Il resto dell'applicazione dipende da `DiarioRepository` e non dalla sua implementazione JSON; gli errori sono segnalati con un'eccezione indipendente dalla tecnologia (`PersistenzaException`).

- **Protezione dello stato.** Lo stato dei personaggi cambia solo attraverso azioni di gioco (`subisciDanno`, `cura`, `potenzia`) che rispettano i limiti; non esistono setter. Le azioni non consentite nello stato corrente (muoversi durante una battaglia, usare un'abilità non pronta, agire a partita conclusa) sono segnalate con `IllegalStateException`.

- **Una sola scena.** La finestra usa un'unica `Scene`; il `Navigatore` cambia schermata sostituendone la radice. Le pagine non si conoscono tra loro: per spostarsi chiedono al navigatore.

## Principi SOLID

| Principio | Applicazione | Limiti noti |
|---|---|---|
| **S** – Single Responsibility | Ogni classe ha una sola responsabilità (tabella sopra) | La descrizione dei tipi è nel modello; per supportare più lingue andrebbe spostata nella vista |
| **O** – Open/Closed | Una nuova abilità o una nuova direzione si aggiungono senza modificare `Battaglia` o `Mappa`; la ricarica è definita da ogni abilità | Un nuovo tipo nel catalogo richiede una nuova costante nell'enum (modifica localizzata). Nuove azioni di battaglia richiedono un nuovo metodo |
| **L** – Liskov Substitution | `Avventuriero` e `Mostro` sono utilizzabili ovunque serva un `Personaggio`; ogni abilità rispetta il contratto di `Abilita` | — |
| **I** – Interface Segregation | `Abilita` e `DiarioRepository` contengono solo i metodi necessari a tutte le implementazioni | — |
| **D** – Dependency Inversion | `Battaglia` dipende da `Abilita`; l'applicazione dipende da `DiarioRepository`; le classi concrete sono create solo nei cataloghi e nel punto di avvio | — |