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
