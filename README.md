# Avanti un altro!

Web app per giocare a voce al gioco finale: rispondi sempre sbagliato, contro il tempo. Alla prima risposta giusta si ricomincia da capo.

**Gioca:** https://gaggioaxel.github.io/avanti-un-altro/

## Le tue domande

Da «Cambia le domande» puoi incollare o scrivere il testo, oppure caricare un file txt o csv. Quelle in elenco si modificano lì. Una domanda per riga, con le due risposte separate da `|` oppure da `;`:

```
Gatto o cane, chi abbaia? | Gatto | Cane
Di che colore è la neve?; Bianca; Nera
```

Poi si tocca la risposta giusta di ogni domanda (nel csv scaricato è già segnata con un asterisco finale). A ogni giro ne escono al massimo 21: se ce ne sono di più, il giro dopo usa prima quelle non ancora uscite.

Le domande caricate restano nel localStorage del browser e non vengono inviate da nessuna parte. «Rimetti le originali» ripristina quelle di partenza.

È un gioco satirico amatoriale, senza legami con il programma televisivo.
