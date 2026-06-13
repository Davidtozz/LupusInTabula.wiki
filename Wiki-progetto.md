## Indice

- [Funzionalità implementate](#funzionalità-implementate)
- [Responsabilità individuate](#responsabilità-individuate-architettura-mvc--service-layer)
- [Classi, interfacce e responsabilità](#classi-interfacce-e-responsabilità-suddivise-per-package)
- [Organizzazione dei dati e persistenza](#organizzazione-dei-dati-e-persistenza)
- [Meccanismi di estensione](#meccanismi-di-estensione)

---

## Funzionalità implementate

- **Ciclo giorno/notte**: il gioco alterna tra le varie fasi di gioco, proprio come nell'originale Lupus in Tabula. 
  - Ogni fase abilita azioni specifiche per i giocatori (attacco, ispezione, votazione).
- **Giocatori AI**: agiscono in base al ruolo: i lupi attaccano i non-lupi, il veggente ispeziona, tutti votano durante la votazione.
- **Storico partite**: A conclusione di una partita, il giocatore può scegliere se persistere i risultati ' può essere salvata su file XML (DOM) e ricaricata (XPath) con tutti i giocatori, la fase, lo storico azioni e il vincitore.
- **Tema scuro**: interfaccia stile GitHub Dark via CSS, con colori distinti per pulsanti azione (rosso attacca, viola indaga, giallo vota, verde avanza fase).

---

## Responsabilità individuate (architettura MVC + Service Layer)

| Livello       | Responsabilità |
|---------------|----------------|
| **View**      | File FXML + CSS. Descrive l'interfaccia e la disposizione degli elementi. Non contiene logica. |
| **Controller**| `MainController`. Gestisce eventi UI, delega operazioni ai service, aggiorna la view tramite binding/proprietà JavaFX. |
| **Service**   | `GiocoService`, `VotazioneService`, `CondizioneVittoriaService`, `StoricoAzioniService`. Contengono la logica di dominio, orchestrano modelli e repository. |
| **Repository** | `GiocoRepository`. Incapsula l'accesso ai dati persistenti (XML). |
| **Model**     | `Gioco`, `Giocatore`, `GiocatoreAi`, `Votazione`, `DatiPartita`. Stato e comportamento del dominio. Usano proprietà JavaFX per esposizione reattiva. |
| **Enum**      | `FaseGioco`, `RuoloGiocatore`, `RisultatoVittoria`. Costanti del dominio con comportamenti associati. |
| **Utility**   | `ControllerUtils`, `GiocoUtils`. Funzioni trasversali non legate a un dominio specifico. |

---

## Classi, interfacce e responsabilità (suddivise per package)

### `enums/` Enumerazioni individuate

| Classe | Responsabilità |
|--------|----------------|
| `FaseGioco` | Definisce le tre fasi (`NOTTE_LUPI`, `NOTTE_VEGGENTE`, `VOTAZIONE_GIORNO`). `next()` restituisce la fase successiva in ciclo. |
| `RuoloGiocatore` | Definisce i tre ruoli (`CONTADINO`, `LUPO`, `VEGGENTE`). `getRandomRole()` assegna un ruolo casuale. |
| `RisultatoVittoria` | Definisce gli esisti partita (`VITTORIA_CONTADINI`, `VITTORIA_LUPI`, `NON_SODDISFATTO`). |

### `models/` Modelli individuati

| Classe / Interfaccia | Responsabilità                                                                                                                 |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `Gioco` | Tiene traccia dei giocatori, della fase di gioco attuale e dello storico azioni. È il modello principale dell'intero progetto. |
| `Giocatore` (sealed) | Modella un giocatore con nome, ruolo e stato in vita. Fornisce `ispezionaGiocatore()` e `attaccaGiocatore()`.                  |
| `GiocatoreAi` | Estende `Giocatore` con `eseguiAzione()` e `vota()`. Tiene traccia di chi ha già ispezionato/attaccato.                        |
| `Votazione` | Mappa `Giocatore → voti`. `registraVoto()` incrementa il contatore, `mostraEsito()` restituisce il più votato.                 |
| `DatiPartita`| Utilizzato per popolare la lista salvataggi senza caricare l'intera partita.                                                   |

### `repository/` Repository Layer

| Classe / Interfaccia | Responsabilità                                                                                            |
|----------------------|-----------------------------------------------------------------------------------------------------------|
| `IGiocoRepository` (package-private) | Contratto per `salvaDatiPartita()`, `caricaDatiPartita()`, `listaSalvataggi()`, `dettaglioSalvataggio()`. |
| `GiocoRepository` | Implementa `IGiocoRepository`. Persiste un `DatiPartita` e lo salva in `partite-salvate/`.                |

### `service/` Service Layer

| Classe / Interfaccia | Responsabilità                                                                                                                                                                                                                     |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `IGiocoService` (package-private) | Contratto per `iniziaPartita()` e `avanzaFase()`.                                                                                                                                                                                  |
| `GiocoService` | Orchestrazione principale: inizializza la partita (crea giocatore umano + AI), avanza la fase, esegue azioni AI, controlla vittoria. Espone `salvaPartita()`, `listaSalvataggi()`, `dettaglioSalvataggio()`, `calcolaVincitore()`. |
| `IVotazioneService` (package-private) | Contratto per `avviaVotazione()`, `votaEspulsione()`, `mostraEsito()`.                                                                                                                                                             |
| `VotazioneService` | Avvia la votazione durante la fase giorno e controlla la condizione di vittoria a seguito di quest'ultima.                                                                                                                         |
| `IStoricoAzioniService` (package-private) | Contratto per `registraAzione()`.                                                                                                                                                                                                  |
| `StoricoAzioniService` | Gestisce lo storico azioni del `Gioco`.                                                                                                                                                                                            |
| `ICondizioneVittoriaService` (package-private) | Contratto per `controllaCondizione()`.                                                                                                                                                                                             |
| `CondizioneVittoriaService` | Conta lupi vivi e contadini vivi; imposta `risultatoVittoria` su `VITTORIA_CONTADINI` o `VITTORIA_LUPI`. Espone il risultato come `SimpleObjectProperty` per i listener JavaFX.                                                    |

### `controller/` Controller JavaFX

| Classe | Responsabilità                                                                                                                                                                                                 |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `MainController` | Gestisce tutti gli eventi FXML (click pulsanti). Responsabile per la creazione partita, configurare i listener di morte e vittoria, mostra i pannelli di gioco. Delega logica di business a servizi e utility. |

### `util/` Utility 

| Classe | Responsabilità |
|--------|----------------|
| `ControllerUtils` | Metodi statici per manipolare la UI: `mostraElementi()`, `nascondiElementi()`, `disabilitaTuttiEccetto()`, `mostraAlertErrore()`, `nessunGiocatoreSelezionato()`. |
| `GiocoUtils` | `generaGiocatoriAi()`: crea N giocatori AI assicurando un bilanciamento ruoli (max 2 lupi, 1 veggente, il resto contadini). |
---

## Organizzazione dei dati e persistenza

I dati sono perlopiù presenti in memoria, durante lo svolgersi di una partita. Alla fine di quest'ultima, il giocatore più scegliere di salvare lo stato dell'ultima partita su disco e visualizzare un riepilogo di quest'ultima in seguito.
Segue il dettaglio di ciascun approccio.
### Stato in memoria

Come anticipato, la maggiorparte dello stato risiede in memoria:
- Dentro la classe `GiocoService`, che contiene il modello `Gioco` come campo, dove risiedono i giocatori, la fase attuale e lo storico azioni. Il servizio espone metodi per interagire con il modello.
- Dentro il service `CondizioneVittoriaService`, che conta i giocatori vivi e determina il vincitore.

### Persistenza su disco (XML)

A fine partita, se il giocatore sceglie di salvare i risultati della partita appena conclusa, il `GiocoRepository` serializza il modello `Gioco` in un file XML così composto:

**Anatomia (XML) di una partita salvata:**
```xml
<partita>
  <meta>
    <dataSalvataggio>2025-06-13T10:30:00</dataSalvataggio>
  </meta>
  <faseAttuale>NOTTE_LUPI</faseAttuale>
  <giocatori>
    <giocatore tipo="UMANO">
      <nome>Tu</nome>
      <ruolo>LUPO</ruolo>
      <vivo>true</vivo>
    </giocatore>
    <giocatore tipo="AI">
      <nome>Giocatore 1</nome>
      <ruolo>CONTADINO</ruolo>
      <vivo>true</vivo>
    </giocatore>
    ...
  </giocatori>
  <vincitore>In corso</vincitore>
  <storico>
    <azione>Gioco avviato. Sei un Lupo.</azione>
    ...
  </storico>
</partita>
```

**Lettura (XPath):** In seguito, tornando alla schermata principale, il repository leggerà le partite salvate attraverso query XPath.

**Scelta progettuale:** ogni file rappresenta un salvataggio indipendente (non c'è un database centralizzato). Al primo salvataggio, la cartella `partite-salvate/` viene creata automaticamente.

---

## Meccanismi di estensione

L'implementazione del progetto presentata è un MVP del gioco originale. Dunque, per aggiungere nuove funzionalità, si può fare riferimento al regolamento completo di Lupus in Tabula:

### 1. Nuovi ruoli 
I ruoli presenti nel gioco originale non si fermano solo al `Contadino`, `Lupo` e al `Veggente`. Ve ne sono molti altri, come la Strega, il Cacciatore, il Folle, ecc. Per aggiungere un nuovo ruolo:
- Modificare l'enum `RuoloGiocatore` con un nuovo ruolo e aggiungere comportamenti specifici per il nuovo ruolo.
- Aggiungere un metodo helper in `Giocatore` (es. `isStrega()`)
- Se necessario, aggiungere una fase in `FaseGioco`. 
- Modificare `GiocatoreAi.eseguiAzione()` per gestire il nuovo ruolo
- Aggiungere il pulsante/azione corrispondente in `MainController` e `main.fxml`

### 2. Nuove fasi (nel caso di comportamenti speciali di alcuni ruoli)
Aggiungere un valore all'enum. `next()` continuerà a ciclare correttamente. Aggiornare `MainController.configuraCambioFase()` per abilitare i pulsanti giusti nella nuova fase.

### 3. Multigiocatore locale/online
Il progetto potrebbe essere esteso per includere funzionalità di rete, permettendo a più giocatori di connettersi e giocare insieme. Alcune idee:
- Creare un nuovo package `network/` con classi per la comunicazione client-server
- Creare un nuovo service `NetworkService` per gestire la logica di rete, tramite un api (per esempio) sviluppata in Spring Boot.
- Modificare `GiocoService` per supportare la sincronizzazione dello stato del gioco tra i client connessi.

### 4. Più opzioni di persistenza
Nel caso in cui si voglia salvare lo stato del gioco in un formato diversio da XML (o dentro un qualunque database relazionare), basterà estendere l'interfaccia `IGiocoRepository` con nuovi metodi per la persistenza (es. `salvaSuDatabase()`, `caricaDaDatabase()`)