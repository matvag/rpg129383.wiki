# Funzionalità

## Panoramica
Il giocatore crea un eroe e attraversa un dungeon composto da una sequenza di stanze.
Ogni stanza può contenere un nemico da combattere, un tesoro o un punto di riposo.
L'ultima stanza ospita il boss finale, il **Drago**: sconfiggerlo significa vincere la partita.

## Funzionalità implementate

### Creazione dell'eroe
- Scelta del **nome** e della **classe** tra tre tipi di eroe:

| Classe | Caratteristiche | Abilità |
|---|---|---|
| **Guerriero** | molta vita e difesa | danno pari all'attacco |
| **Mago** | poca vita | aggiunge un potere magico fisso al danno |
| **Ladro** | equilibrato | 30% di probabilità di colpo critico (danno doppio) |

- Ogni eroe parte con una **pozione** nell'inventario.

### Dungeon generato casualmente
- Il dungeon ha **8 stanze**, generate in modo casuale a ogni partita.
- La **prima stanza** è sempre un combattimento e l'**ultima** è sempre il boss.
- Le stanze intermedie possono essere:
  - **Combattimento**: un nemico casuale tra Goblin, Scheletro e Orco;
  - **Tesoro**: oro e un oggetto casuale (pozione o arma);
  - **Riposo**: l'eroe recupera metà della vita massima.

### Combattimento a turni
- A ogni azione dell'eroe segue la risposta del nemico.
- Azioni disponibili:
  - **Attacca**: il danno dipende dalla classe dell'eroe, ridotto dalla difesa del nemico;
  - **Usa oggetto**: usa una pozione o impugna un'arma (consuma il turno);
  - **Fuggi**: 50% di probabilità di riuscire.
- Ogni evento viene raccontato nel registro mostrato a schermo.
- Sconfiggere un nemico dà **esperienza** e **oro**.

### Progressione
- Raggiunta la soglia di esperienza l'eroe **sale di livello**: le statistiche aumentano
  (in modo diverso per ogni classe) e la vita viene ripristinata.
- Servono 100 punti esperienza per il livello 2, 200 per il 3, e così via.

### Inventario ed equipaggiamento
- Inventario con capacità massima di 10 oggetti.
- **Pozioni**: ripristinano punti vita.
- **Armi**: aumentano l'attacco; impugnando una nuova arma, la precedente torna nell'inventario.

### Salvataggio e caricamento
- L'eroe può essere **salvato** fuori dai combattimenti.
- Dal menu iniziale si può **caricare** l'eroe salvato, con livello, oro, vita, inventario
  e arma impugnata, e farlo ripartire in un nuovo dungeon.

### Fine della partita
- **Vittoria**: l'eroe sconfigge il drago.
- **Sconfitta**: la vita dell'eroe arriva a zero.
- **Fuga dal boss**: la partita termina senza vittoria.

## Interfaccia grafica
L'applicazione è composta da tre schermate:
1. **Menu iniziale**: nuova partita, carica eroe, esci;
2. **Creazione dell'eroe**: nome e classe;
3. **Schermata di gioco**: stato dell'eroe e del nemico con barre della vita, racconto degli
   eventi, inventario e comandi (Avanza, Attacca, Fuggi, Usa oggetto, Salva, Menu).