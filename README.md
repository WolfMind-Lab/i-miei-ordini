# I miei ordini — PWA

App web installabile per tracciare acquisti, importi, quantità, date, corrieri, tracking e stato di consegna.

## Pubblicazione GitHub Pages
1. Carica tutti i file e la cartella `icons` nella root del repository (branch `main`).
2. GitHub → repository Settings → Pages.
3. Source: **Deploy from a branch**; branch `main`; folder `/(root)`; Save.
4. Attendi il link Pages e aprilo in Safari su iPhone.
5. Safari → Condividi → **Aggiungi alla schermata Home**.

## Backup e dati
- Registro salvato localmente nel browser tramite localStorage.
- Esporta backup JSON e CSV; importa un backup JSON (aggiungi o sostituisci).
- Il service worker cache-a la shell dell'app per utilizzo offline dopo la prima visita.

**Limite trasparente:** non è attiva la sincronizzazione cloud tra dispositivi. GitHub Pages è hosting statico e non è un database privato. Non inserire dati personali sensibili nel repository. Conserva periodicamente il backup esportato in iCloud Drive/File.

## Aggiornamento
Sostituisci i file nel repository con la nuova versione. Se la PWA mostra la versione precedente, chiudila e riaprila dopo qualche istante per aggiornare la cache.

## Correzione iPhone / Safari (V7)
- Campi di testo, select e textarea impostati ad almeno 16 px: evita il focus-zoom automatico di Safari.
- Lo scroll del modulo consente anche il gesto pinch-to-zoom (`pan-y pinch-zoom`), non blocca più lo zoom con due dita.
- Il campo attivo viene mantenuto visibile dopo il ridimensionamento della viewport causato dalla tastiera, intervenendo solo sullo scroll interno.
- Data odierna costruita in formato ISO `YYYY-MM-DD`, affidabile per i campi data.
- Cache PWA aggiornata con una nuova revisione, così il service worker non serve la precedente shell.


## V8 — Prezzi completi nella scheda ordine
- Le schede nella schermata principale mostrano, per ciascun articolo, il prezzo unitario di riferimento barrato, il prezzo una tantum e il prezzo Iscriviti e risparmia, se registrati.
- Il totale effettivamente pagato resta in evidenza; il subtotale e gli sconti registrati sono mostrati separatamente.
- In Modifica ordine, inserire i due prezzi di acquisto nelle sezioni dei dettagli articolo. I dati già salvati restano compatibili; i nuovi campi sono facoltativi.


## V9 — Prezzi scelti, checkout Amazon e riepilogo scaricabile
- Ogni articolo registra la modalità effettivamente scelta: **Acquisto una tantum** oppure **Iscriviti e risparmia**. Nella scheda ordine viene mostrato soltanto il prezzo della modalità selezionata; il prezzo di riferimento resta barrato.
- Il riepilogo ordine distingue subtotale articoli, spedizione, spese di importazione e sconti separati: abbonamento, multi-articolo, coupon, consegna non urgente e altri sconti.
- La consegna non urgente (3%) è memorizzata come modalità. Il calcolo dello sconto usa la base dei prodotti idonei e la percentuale inserita; va registrato solo se effettivamente applicato da Amazon.
- Ogni scheda dispone di **Riepilogo / ricevuta**: scarica un documento HTML simulato, stampabile o salvabile in PDF. È chiaramente indicato come non fiscale.
- Compatibilità: resta la chiave `imieiordini-v4`; i dati precedenti e gli ordini già salvati vengono mantenuti. I nuovi campi sono aggiuntivi.
- Cache PWA aggiornata alla V9.

## Aggiornamento sicuro
1. Esporta prima un backup JSON dall'app.
2. Sostituisci `index.html` e `sw.js` nel repository GitHub Pages.
3. Non rimuovere `manifest.webmanifest` e `icons/`.
4. Dopo il deploy, chiudi e riapri l'app dalla schermata Home o Safari. Se la vecchia shell resta in cache, ricarica il sito.
5. Verifica un ordine di prova, il riepilogo scaricabile e il backup. Poi elimina l'ordine di prova.


## V10 — Verifica importi e riepilogo più completo
- Nel modulo, il totale teorico viene confrontato con il totale digitato dalla ricevuta. Se non coincide, l'app segnala la differenza senza impedire il salvataggio: il totale effettivamente pagato resta quello riportato dalla ricevuta.
- La voce relativa alla consegna non urgente è descritta come sconto effettivamente applicato; il 3% è solo calcolabile sui prodotti idonei e va inserito tra gli sconti solo se risulta nel checkout/riepilogo.
- Il riepilogo simulato include anche i dettagli dei pacchi e della consegna, oltre a offerta e coupon.
- Esportazione CSV ampliata con voci economiche, modalità scelta per articolo e informazioni sui pacchi.
- Cache PWA aggiornata alla V10.


## V11 — Migliorie di leggibilità
- Etichetta PAGATO separata e allineata sopra l'importo, evitando che appaia attaccata al totale.
- Intestazione ordine più robusta su schermi stretti: il numero ordine può andare a capo senza sovrapporsi al prezzo.
- Riepilogo economico disposto su righe separate: articoli, spedizione, importazione, singoli sconti, totale prima degli sconti, risparmi registrati e totale effettivamente pagato.
- Evidenza visiva dedicata al totale pagato.
- Cache PWA aggiornata alla V11.
