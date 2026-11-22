# Estendibilità

Il progetto è pensato per aggiungere nuove funzionalità **senza riscrivere il codice esistente**.
Questo è possibile grazie a interfacce, classi astratte ed enum.

## Aggiungere un nuovo nemico
Basta una riga nell'enum `TipoNemico`:

```java
TROLL("Troll", 120, 18, 8, 80, 40),
```

Il nuovo nemico compare **automaticamente** nel dungeon: `GeneratoreDungeon` legge tutti i
valori dell'enum.

## Aggiungere una nuova classe di eroe
1. Creare una classe che estende `Eroe` (es. `Paladino`) e implementare `calcolaDanno()`,
   `potenziaPerLivello()` e `getTipo()`.
2. Aggiungere il valore all'enum `TipoEroe`.
3. Aggiungere un caso in `FabbricaEroi`.

La schermata di creazione dell'eroe mostra il nuovo tipo **da sola**, perché crea un bottone
per ogni valore di `TipoEroe`.

## Aggiungere un nuovo oggetto
1. Creare una classe che estende `OggettoBase` (es. `Armatura`) e implementare `usa(Eroe)`.
2. Per poterlo salvare: aggiungere il valore a `TipoOggetto` e gestirlo in `DatiOggetto`.

L'eroe, l'inventario e la GUI funzionano già con qualsiasi `Oggetto`.

## Aggiungere un nuovo tipo di stanza
1. Creare una classe che implementa l'interfaccia `Stanza` (es. `StanzaTrappola`).
2. Aggiungere il valore a `TipoStanza` e farla generare in `GeneratoreDungeon`.

`Partita` non va modificata: lavora con qualsiasi `Stanza`.

## Cambiare il modo di salvare
Creare una nuova classe che implementa `GestoreSalvataggi` (es. `SalvataggioDatabase`) e usarla
in `AppDungeon` al posto di `SalvataggioJson`. Il resto del gioco non cambia.

## Riepilogo

| Cosa aggiungere | Dove intervenire | Cosa resta invariato |
|---|---|---|
| Nemico | 1 riga in `TipoNemico` | tutto il resto |
| Classe di eroe | nuova sottoclasse di `Eroe` + `TipoEroe` + `FabbricaEroi` | combattimento, partita, GUI |
| Oggetto | nuova sottoclasse di `OggettoBase` | eroe, inventario, GUI |
| Stanza | nuova classe che implementa `Stanza` | `Partita` |
| Salvataggio | nuova classe che implementa `GestoreSalvataggi` | tutto il resto |
| Interfaccia grafica | nuova GUI | `model` e `logica` |