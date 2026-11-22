# Classi e interfacce

## Gerarchie principali

```
Combattente (interfaccia)
   └── Personaggio (astratta)
          ├── Eroe (astratta)
          │     ├── Guerriero
          │     ├── Mago
          │     └── Ladro
          └── Nemico

Oggetto (interfaccia)
   └── OggettoBase (astratta)
          ├── Pozione
          └── Arma

Stanza (interfaccia)
   ├── StanzaCombattimento
   │     └── StanzaBoss
   ├── StanzaTesoro
   └── StanzaRiposo

GestoreSalvataggi (interfaccia)
   └── SalvataggioJson

Navigatore (interfaccia)
   └── AppDungeon
```

---

## Package `interfaces`

| Interfaccia | Responsabilità | Metodi |
|---|---|---|
| **Combattente** | Definisce chi può partecipare a un combattimento | `getNome()`, `getPuntiVita()`, `isVivo()`, `attacca(Combattente)`, `subisciDanno(int)` |
| **Oggetto** | Definisce un oggetto che l'eroe può possedere e usare | `getNome()`, `getDescrizione()`, `getValore()`, `usa(Eroe)` |
| **Stanza** | Definisce una stanza del dungeon e cosa accade quando l'eroe vi entra | `getTipo()`, `entra(Eroe)`, `getNemico()` (metodo `default`, di base nessun nemico) |
| **GestoreSalvataggi** | Definisce come salvare e caricare l'eroe, senza vincolare il formato | `salva(Eroe)`, `carica()`, `esisteSalvataggio()` |
| **Navigatore** | Permette alle schermate di cambiare schermata senza conoscere la finestra | `mostraMenu()`, `mostraCreazioneEroe()`, `nuovaPartita(...)`, `caricaPartita()` |

---

## Package `model`

### Personaggio *(classe astratta, implementa Combattente)*
Base comune di eroi e nemici. Gestisce nome, punti vita, attacco e difesa.
- `attacca(bersaglio)`: uguale per tutti, usa `calcolaDanno()`.
- `subisciDanno(danno)`: il danno è ridotto dalla difesa, con un minimo di 1.
- `cura(quantita)`: non supera mai la vita massima.
- `calcolaDanno()`: **astratto**, ogni sottoclasse lo calcola a modo suo.
- `potenzia(...)`, `impostaPuntiVita(...)`: `protected`, usati solo dalle sottoclassi.

### Eroe *(classe astratta, estende Personaggio)*
Personaggio controllato dal giocatore: gestisce livello, esperienza, oro, inventario e arma impugnata.
- `guadagnaEsperienza(punti)`: fa salire di livello quando si raggiunge la soglia (*Template Method*: il passaggio di livello è uguale per tutti, la crescita la decide la sottoclasse con `potenziaPerLivello()`).
- `usaOggetto(oggetto)`: toglie l'oggetto dall'inventario e ne applica l'effetto.
- `equipaggia(arma)`: impugna l'arma; quella precedente torna nell'inventario.
- `getAttacco()`: ridefinito per includere il bonus dell'arma.
- `ripristinaProgressi(...)`: riporta un eroe appena creato ai valori di un salvataggio.

### Guerriero, Mago, Ladro *(estendono Eroe)*
Definiscono statistiche iniziali, crescita per livello e modo di calcolare il danno.

| Classe | `calcolaDanno()` | `potenziaPerLivello()` |
|---|---|---|
| Guerriero | attacco | +15 vita, +3 attacco, +2 difesa |
| Mago | attacco + potere magico | +8 vita, +4 attacco, +1 difesa |
| Ladro | attacco, doppio in caso di critico | +10 vita, +3 attacco, +1 difesa |

Il `Ladro` riceve un `Dado` dal costruttore per decidere i colpi critici.

### Nemico *(estende Personaggio)*
Personaggio controllato dal gioco. Statistiche e ricompense (esperienza e oro) derivano dal suo `TipoNemico`.

### OggettoBase *(classe astratta, implementa Oggetto)*
Dati comuni a tutti gli oggetti (nome e valore).
Ridefinisce **`equals` e `hashCode`**: due oggetti sono uguali se hanno la stessa classe e lo stesso nome.
Questo permette all'inventario di trovare e rimuovere un oggetto uguale e di raggrupparli in una `Map`.
`toString()` restituisce nome e descrizione, ed è usato dalla lista dell'inventario nella GUI.

### Pozione, Arma *(estendono OggettoBase)*
- `Pozione.usa(eroe)`: cura l'eroe.
- `Arma.usa(eroe)`: viene impugnata dall'eroe.

### Inventario
Contiene gli oggetti dell'eroe in un **`ArrayList`** con capacità massima.
- `aggiungi`, `rimuovi`, `contiene`: `rimuovi` e `contiene` usano `equals`.
- `getOggetti()`: restituisce una lista **non modificabile**.
- Metodi con **stream**: `getPozioni()` (filter + map), `getValoreTotale()` (mapToInt + sum),
  `getOggettiRaggruppati()` (groupingBy, restituisce una `Map<Oggetto, Long>`).

## Package `model.stanze`

| Classe | Responsabilità |
|---|---|
| **StanzaCombattimento** | Contiene un nemico, restituito da `getNemico()` |
| **StanzaBoss** | Estende `StanzaCombattimento`: ultima stanza, con il drago |
| **StanzaTesoro** | Dà oro e, se c'è spazio nell'inventario, un oggetto |
| **StanzaRiposo** | Cura l'eroe di metà della vita massima |

---

## Package `logica`

### Combattimento
Gestisce uno scontro a turni tra eroe e nemico.
- Azioni del giocatore (pubbliche): `attacca()`, `usaOggetto(oggetto)`, `fuggi()`.
- Regole interne (private): `turnoNemico()`, `vittoria()`.
- Lo stato è un `StatoCombattimento` (`IN_CORSO`, `VITTORIA`, `SCONFITTA`, `FUGA`).
- Gli eventi vengono scritti in un **registro** (`List<String>`) che la GUI mostra.

### Partita
Gestisce il percorso dell'eroe attraverso la lista di stanze.
- `avanza()`: entra nella stanza successiva e, se c'è un nemico, crea un `Combattimento`.
- `puoAvanzare()`, `isInCombattimento()`, `isFinita()`, `isVinta()`, `isPersa()`: lo stato della partita.
- Riceve le stanze dall'esterno e lavora solo con l'interfaccia `Stanza`.

### GeneratoreDungeon
Crea casualmente la lista di stanze: la prima è sempre un combattimento, l'ultima il boss.
Usa un tiro di dado per scegliere il tipo di stanza e il metodo generico `scegliCasuale(List<T>)`
per pescare nemici e tesori.

### FabbricaEroi
Crea l'eroe corretto a partire dal suo `TipoEroe` (pattern *Factory*).
Usata sia dalla GUI per una nuova partita, sia dal caricamento dei salvataggi.

---

## Package `persistenza`

| Classe | Responsabilità |
|---|---|
| **DatiOggetto** | Copia semplice di un oggetto (tipo, nome, valore, effetto) da scrivere in JSON; `creaOggetto()` lo ricrea |
| **DatiEroe** | Copia semplice dell'eroe da scrivere in JSON; `creaEroe()` lo ricrea |
| **SalvataggioJson** | Implementa `GestoreSalvataggi`: scrive e legge il file `saves/eroe.json` con Gson |

I dettagli sono nella pagina [Persistenza dei dati](Persistenza-dei-dati).

---

## Package `gui`

| Classe | Responsabilità |
|---|---|
| **AppDungeon** | Applicazione JavaFX: apre la finestra, implementa `Navigatore` e collega tutti i componenti (crea l'eroe, genera il dungeon, avvia la partita) |
| **SchermataMenu** | Menu iniziale: nuova partita, carica eroe, esci |
| **SchermataCreazioneEroe** | Scelta di nome e classe; crea un pulsante per ogni valore di `TipoEroe` |
| **SchermataGioco** | Schermata principale: stato di eroe e nemico, racconto, inventario e comandi. Chiama la logica e si ridisegna con `aggiorna()` |
| **Avvisi** | Mostra le finestre di avviso e di errore |

Lo stile grafico è nel file `src/main/resources/stile.css`, separato dal codice Java.

---

## Package `enums`

| Enum | Valori | Uso |
|---|---|---|
| **TipoEroe** | GUERRIERO, MAGO, LADRO | Classi selezionabili, con nome e descrizione |
| **TipoNemico** | GOBLIN, SCHELETRO, ORCO, DRAGO | Statistiche e ricompense di ogni nemico |
| **TipoStanza** | COMBATTIMENTO, TESORO, RIPOSO, BOSS | Tipo di ogni stanza, mostrato nella GUI |
| **StatoCombattimento** | IN_CORSO, VITTORIA, SCONFITTA, FUGA | Stato di uno scontro |
| **TipoOggetto** | POZIONE, ARMA | Tipo di oggetto nel file di salvataggio |

## Package `utils`

| Classe | Responsabilità |
|---|---|
| **Dado** | Genera numeri casuali: `tira(min, max)` e `probabilita(percentuale)` |

## Classe `Main`
Punto di avvio del programma: lancia l'applicazione JavaFX (`AppDungeon`).

---

## Entità e valori: uso di `equals`

- Gli **oggetti** (`Pozione`, `Arma`) sono **valori**: due "Pozione piccola" sono
  intercambiabili, quindi `OggettoBase` ridefinisce `equals` e `hashCode`.
- I **personaggi** sono **entità**: due goblin con le stesse statistiche restano due
  nemici distinti, quindi per loro si mantiene l'`equals` predefinito di Java (identità).