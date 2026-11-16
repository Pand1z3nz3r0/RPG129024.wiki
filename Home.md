# Lumen – Documentazione del progetto

**Lumen** è un gioco di ruolo a turni sviluppato in Java con interfaccia grafica JavaFX, realizzato per il corso di Metodologie di Programmazione (A.A. 2025/26).

> Morvath, il Signore delle Ombre, ha rapito la principessa Elyra di Roccafiorita e l'ha trascinata nelle profondità di Ombrafonda. Un avventuriero, armato solo della propria forza e di una lanterna, deve attraversare la caverna, sconfiggere le creature che la abitano e raggiungere la porta che conduce al cuore del dungeon.

Il gioco è il contesto del progetto, non il suo fine: l'obiettivo è un sistema **modulare, estendibile e manutenibile**, in cui ogni scelta architetturale sia motivata. Per questo la documentazione insiste soprattutto su *chi fa cosa* (responsabilità), *perché* (scelte di progetto) e *dove il sistema è pronto a crescere* (punti di estensione).

Per la descrizione del gioco e le istruzioni di esecuzione si veda il [README](../).

## Indice

| Pagina | Contenuto |
|---|---|
| [[Funzionalità]] | Funzionalità implementate, schermate e funzionalità previste |
| [[Responsabilità]] | Organizzazione in aree, responsabilità di ogni classe e principi SOLID |
| [[Scelte di progetto]] | Decisioni prese durante lo sviluppo e loro motivazioni |
| [[Classi e interfacce]] | Classi e interfacce, package per package, e relazioni principali |
| [[Dati e persistenza]] | Organizzazione dei dati e salvataggio del diario delle avventure |
| [[Come estendere]] | Punti di estensione: cosa è già predisposto e cosa va aggiunto |
| [[Dichiarazione uso AI]] | Strumenti di AI utilizzati, scopi e parti coinvolte |

## Architettura in breve

```
                ┌──────────────────────────────┐
                │            view              │  JavaFX: pagine, navigazione,
                │  Navigatore · Pagina* · ...  │  testi e risorse grafiche
                └──────┬────────────────┬──────┘
                       │ usa            │ usa
                       ▼                ▼
        ┌───────────────────┐   ┌───────────────────┐
        │       model       │◄──│    persistence    │  diario delle avventure
        │ regole del gioco  │   │  (interfaccia +   │  su file JSON
        │ (nessuna dipend.  │   │   implementazione │
        │  da JavaFX o file)│   │   JSON)           │
        └───────────────────┘   └───────────────────┘
```

Il **modello** non conosce né l'interfaccia grafica né la persistenza: tutte le dipendenze vanno verso di lui.