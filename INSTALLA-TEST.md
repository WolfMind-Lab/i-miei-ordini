# I miei ordini – aggiornamento test v4

## Caricamento nel repository GitHub
Nel repository `WolfMind-Lab/i-miei-ordini`, branch `main`, sostituire:
- `index.html` con quello contenuto in questa cartella
- `sw.js` con quello contenuto in questa cartella

Non eliminare `manifest.webmanifest` né la cartella `icons`: sono già presenti nel repository.

Da GitHub mobile/browser: apri il file, menu `...`/matita oppure Add file → Upload files, carica i due file e conferma il commit.

## Attivare GitHub Pages
Repository → Settings → Pages → Build and deployment:
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/(root)`
- Save

Attendi la pubblicazione e apri l'indirizzo Pages in Safari.

## Installazione su iPhone
Safari → Condividi → Aggiungi alla schermata Home.

## Test suggerito
1. Crea un ordine con 2 articoli.
2. Inserisci prezzo di riferimento, offerta e coupon, e il totale realmente pagato.
3. Aggiungi 2 pacchi con date previste differenti.
4. Segna la data effettiva di consegna (es. prevista 29/11, arrivata 28/11).
5. Esporta JSON, elimina un ordine di prova e importa il backup per verificare il ripristino.

I dati sono conservati sul dispositivo/browser. Il backup JSON include gli articoli, le promozioni e i dettagli dei pacchi. Non è prevista sincronizzazione cloud automatica.

## Verifica V7: iPhone Safari
6. Apri il modulo e tocca un campo: non deve ingrandire automaticamente la pagina.
7. Con la tastiera aperta, scorri il modulo e prova il pinch-to-zoom con due dita.
8. Verifica che il campo attivo rimanga visibile e che Salva/Annulla restino raggiungibili.
9. Dopo l'aggiornamento, ricarica la PWA: la cache è stata revisionata per la V7.


## V8 — Prezzi completi nella scheda ordine
- Le schede nella schermata principale mostrano, per ciascun articolo, il prezzo unitario di riferimento barrato, il prezzo una tantum e il prezzo Iscriviti e risparmia, se registrati.
- Il totale effettivamente pagato resta in evidenza; il subtotale e gli sconti registrati sono mostrati separatamente.
- In Modifica ordine, inserire i due prezzi di acquisto nelle sezioni dei dettagli articolo. I dati già salvati restano compatibili; i nuovi campi sono facoltativi.
