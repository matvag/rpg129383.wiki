# Persistenza dei dati

## Cosa si salva
Il giocatore può salvare il proprio **eroe** con il bottone **Salva** (solo fuori dai combattimenti)
e ricaricarlo dal menu con **Carica eroe**.

Vengono salvati: nome, classe, livello, esperienza, oro, punti vita, inventario e arma impugnata.
Al caricamento l'eroe riparte in un nuovo dungeon.

## Dove e in che formato
I dati vengono salvati nel file `saves/eroe.json`, in formato **JSON**, usando la libreria **Gson**.

```json
{
  "nome": "Aldor",
  "tipo": "GUERRIERO",
  "livello": 2,
  "esperienza": 20,
  "oro": 35,
  "puntiVita": 135,
  "inventario": [
    { "tipo": "POZIONE", "nome": "Pozione piccola", "valore": 10, "effetto": 20 }
  ],
  "armaEquipaggiata": { "tipo": "ARMA", "nome": "Spada Corta", "valore": 30, "effetto": 3 }
}
```

## Le classi coinvolte

| Classe | Compito |
|---|---|
| `GestoreSalvataggi` | Interfaccia con i metodi `salva`, `carica`, `esisteSalvataggio` |
| `SalvataggioJson` | La implementa: scrive e legge il file con Gson |
| `DatiEroe`, `DatiOggetto` | Copie semplici dell'eroe e degli oggetti, pronte per il JSON |

## Come funziona

```
Salvare:   Eroe  →  DatiEroe  →  testo JSON  →  file
Caricare:  file  →  testo JSON  →  DatiEroe  →  Eroe
```

Al caricamento l'eroe viene ricreato con `FabbricaEroi` (in base al tipo salvato) e riportato
al livello giusto con `ripristinaProgressi`.

## Perché è fatto così
- **Si salva una copia semplice e non l'`Eroe` stesso:** `Eroe` è una classe astratta, e Gson
  non saprebbe se ricreare un Guerriero, un Mago o un Ladro. Per questo nel file viene salvato
  anche il tipo.
- **Il resto del gioco usa solo l'interfaccia `GestoreSalvataggi`.