# Architettura e responsabilità

## Organizzazione in package

Tutte le classi si trovano nel package `it.unicam.cs.mpgc.rpg129383`, suddiviso in
sottopackage. Ogni sottopackage raccoglie classi con la **stessa responsabilità**.

```
it.unicam.cs.mpgc.rpg129383
├── Main                  avvio dell'applicazione
├── enums/                tipi del gioco (eroi, nemici, stanze, stati, oggetti)
├── interfaces/           contratti: Combattente, Oggetto, Stanza, GestoreSalvataggi, Navigatore
├── model/                le entità del gioco: personaggi, oggetti, inventario
│   └── stanze/           i diversi tipi di stanza
├── logica/               le regole del gioco: combattimento, partita, generazione del dungeon
├── persistenza/          salvataggio e caricamento in formato JSON
├── gui/                  interfaccia grafica JavaFX
└── utils/                strumenti di supporto (Dado)
```

| Package | Responsabilità |
|---|---|
| `enums` | Definire i **valori fissi** del gioco e i loro dati (statistiche dei nemici, descrizione delle classi di eroe…) |
| `interfaces` | Definire **cosa** si può fare, senza dire **come** |
| `model` |  gli elementi del gioco e il loro stato |
| `logica` | regole dei turni, avanzamento, vittoria e sconfitta |
| `persistenza` | **Conservare** i dati tra un'esecuzione e l'altra |
| `gui` | **Mostrare** il gioco e raccogliere le azioni del giocatore |
| `utils` | Fornire **strumenti generici** riutilizzabili |


## Principi SOLID applicati

### S – Single Responsibility
Ogni classe ha un solo compito. Alcuni esempi:
- `Inventario` conserva gli oggetti; `Eroe` decide come usarli.
- `Combattimento` gestisce un singolo scontro; `Partita` gestisce il percorso tra le stanze;
  `GeneratoreDungeon` crea le stanze.
- `DatiEroe` si occupa del formato del salvataggio; `SalvataggioJson` di leggere e scrivere il file.
- Le schermate della GUI mostrano i dati, ma le regole restano in `Partita` e `Combattimento`.

### O – Open/Closed
Il codice si estende senza modificare le classi esistenti:
- un **nuovo nemico** si aggiunge con una riga nell'enum `TipoNemico` e compare
  automaticamente nel dungeon;
- una **nuova stanza** si aggiunge implementando l'interfaccia `Stanza`;
- un **nuovo oggetto** si aggiunge estendendo `OggettoBase`;
- un **nuovo modo di salvare** si aggiunge implementando `GestoreSalvataggi`.

### L – Liskov Substitution
Ovunque si usi un `Eroe` si può usare un `Guerriero`, un `Mago` o un `Ladro`; ovunque si
usi una `Stanza` va bene qualsiasi tipo di stanza. Le sottoclassi rispettano il
comportamento della classe padre.

### I – Interface Segregation
Le interfacce sono piccole e mirate: `Combattente` contiene solo ciò che serve per
combattere, `Oggetto` solo ciò che serve per usare un oggetto, `Navigatore` solo i
metodi per cambiare schermata.

### D – Dependency Inversion
Le classi dipendono da astrazioni, non da implementazioni concrete:
- `Partita` lavora con l'interfaccia `Stanza` e riceve le stanze dall'esterno;
- la GUI usa `GestoreSalvataggi` e non sa che il salvataggio avviene in JSON;
- le schermate usano l'interfaccia `Navigatore` e non conoscono la classe `AppDungeon`;
- `Ladro`, `Combattimento` e `GeneratoreDungeon` ricevono il `Dado` dal costruttore
  (*dependency injection*).

## Classi astratte e interfacce: criterio di scelta

| Usata una **classe astratta** quando… | Usata un'**interfaccia** quando… |
|---|---|
| le sottoclassi condividono **campi** e codice | serve solo un **contratto** (cosa si può fare) |
| `Personaggio`, `Eroe`, `OggettoBase` | `Combattente`, `Oggetto`, `Stanza`, `GestoreSalvataggi`, `Navigatore` |

`Stanza` è un'interfaccia perché non ha campi in comune: il metodo `getNemico()` è un
metodo `default` che restituisce "nessun nemico", e solo le stanze di combattimento
lo ridefiniscono.

## Altre scelte di Clean Code
- **Nomi significativi** in italiano per classi, metodi e variabili.
- **Costanti con nome** al posto di numeri "magici" (es. `PROBABILITA_FUGA`, `DANNO_MINIMO`).
- **Incapsulamento:** campi `private`; i metodi per le sottoclassi sono `protected`
  (es. `potenzia`, `impostaPuntiVita`); le liste restituite all'esterno sono non modificabili.
- **Metodi brevi e scritti come una frase** con un compito preciso e uso degli **stream** dove rendono il codice più leggibile.

## Uso di Git
Ogni funzionalità è stata sviluppata su un **branch dedicato** e poi unita a `master` con un
merge `--no-ff`, così nella storia resta visibile come è stato organizzato il lavoro.
Prefissi usati: `feature/` (nuove funzionalità), `fix/` (correzioni di errori), `docs/` (documentazione).