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


## V9 — Test prezzi, sconti e documento
10. In un ordine prova, registra il prezzo di riferimento e i due prezzi di acquisto; scegli una sola modalità e verifica che la scheda mostri solo quella.
11. Inserisci un checkout di prova: articoli 453,45 €, importazione 6,10 €, Iscriviti e risparmia 10,80 €, sconto multi-articolo 4,74 €, coupon 2,01 €, totale effettivamente pagato 442,00 €. Il riepilogo teorico deve risultare 442,00 €.
12. Prova la consegna non urgente: seleziona la modalità, inserisci una base idonea di 100 € e premi “Calcola e registra”; la stima al 3% deve essere 3,00 €. Non applicare lo sconto se non compare nella ricevuta reale.
13. Dalla scheda scarica il riepilogo simulato e aprilo; verifica articoli, sconti, totale e indicazione “non fiscale”.
14. Esporta e reimporta un backup per verificare che i nuovi campi e i dati precedenti siano conservati.


## V10 — Controlli aggiuntivi
15. Inserisci un totale pagato che differisce di pochi centesimi dal totale calcolato: l'app mostra lo scostamento, ma consente di salvare il valore esatto della ricevuta.
16. Verifica che la modalità selezionata sia l'unica mostrata nella scheda ordine; il prezzo di riferimento rimane barrato.
17. Scarica il riepilogo simulato e controlla che riporti anche stato, tracking e date di ciascun pacco.
18. Esporta il CSV dettagliato e verifica le colonne relative a prezzi, sconti, articoli e spedizioni.
19. Aggiorna la PWA e controlla che il service worker V10 sia installato. Prima di aggiornare, esporta il backup JSON.


## V11 — Test grafico mobile
20. Apri una scheda ordine con numero lungo e importo pagato: PAGATO deve comparire sopra il prezzo, senza sovrapposizioni.
21. Verifica su iPhone in larghezza ridotta: il numero ordine può andare a capo e il prezzo resta leggibile.
22. Controlla che ogni voce economica sia su una riga distinta e che il totale pagato sia evidenziato.
23. Dopo il deploy, aggiorna la PWA e verifica che la cache sia V11. Fai prima un backup dei dati.
