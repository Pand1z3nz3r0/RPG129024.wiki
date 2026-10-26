# Come estendere il progetto

## Nuova abilità
1. Creare in `model.abilita` una classe che implementi `Abilita`.
2. Definire nome, descrizione, ricarica ed effetto nel metodo `usa`.
3. Associarla a un tipo in `TipoAvventuriero`.

`Battaglia` usa le abilità attraverso l'interfaccia e non richiede modifiche.

## Nuovo tipo di avventuriero
Aggiungere una costante in `TipoAvventuriero` con nome, descrizione, HP, AD, abilità e disponibilità.
La schermata di scelta legge l'elenco dal catalogo e mostra il nuovo tipo automaticamente. Con `disponibile = false` il tipo è visibile ma non selezionabile (come il Tank).

## Tipo di personaggio con comportamento proprio
1. Creare una sottoclasse di `Avventuriero` o di `Mostro` (ad esempio `Tank`).
2. Ridefinire con `@Override` i metodi che cambiano comportamento (ad esempio `subisciDanno` per applicare l'armatura).
3. Fare in modo che il catalogo crei la sottoclasse.

Grazie al polimorfismo, `Battaglia`, `Mappa` e `Partita` funzionano senza modifiche.

## Nuovo mostro
1. Aggiungere una costante in `TipoMostro` con nome, HP e AD.
2. Posizionarlo nella mappa.

## Nuova mappa o nuovi livelli
La disposizione di caselle, mostri e porta è definita nel costruttore di `Mappa`. Per più livelli è prevista la creazione di mappe con disposizioni diverse (ad esempio caricate da file), mantenendo invariato il metodo `muovi`.
Nuovi tipi di casella (ad esempio muri o trappole) si aggiungono in `TipoCasella`; `MURO` è già previsto.

## Nuova azione in battaglia
Le azioni sono metodi di `Battaglia` (`attaccoBase`, `usaAbilita`). Una nuova azione, come la pozione, si aggiunge con un nuovo metodo che riusa la conclusione del turno (contrattacco ed `EsitoTurno`). Con molte azioni, l'evoluzione prevista è un'interfaccia `Azione` (pattern Command).

## Nuove regole di ricompensa
Le percentuali sono costanti in `Partita` (`BONUS_HP`, `BONUS_AD`, `CURA_VITTORIA`); regole diverse si applicano modificando `assegnaRicompensa`, senza toccare `Battaglia` né `Personaggio`.

## Nuovo sistema di salvataggio
Creare una classe che implementi `DiarioRepository` (ad esempio su database) e usarla al posto di `JsonDiarioRepository` nel punto di avvio. Il resto dell'applicazione non cambia.

## Nuova interfaccia
Il modello non dipende da JavaFX: un'interfaccia diversa (web, mobile, console) può usare direttamente `Partita`, `Mappa` e `Battaglia`, inoltrando le azioni del giocatore e mostrando i dati restituiti.