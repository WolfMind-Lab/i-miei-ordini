I MIEI ORDINI — VERSIONE 6 STABILE

Questa versione mantiene la struttura e le funzioni della V5 e applica correzioni mirate all'interfaccia del modulo ordine su iPhone.

MIGLIORAMENTI V6
- L'intestazione del modulo e i pulsanti Salva/Annulla restano separati dall'area che scorre.
- Il modulo utilizza un unico contenitore di scorrimento interno.
- Il focus sui campi non richiama più scrollIntoView sull'intera pagina: lo spostamento viene regolato solo dentro il pannello del modulo, evitando salti del blocco durante la compilazione.
- Campi data e controlli hanno larghezza contenuta nel proprio riquadro, per evitare fuoriuscite orizzontali.
- Scroll anchoring e overscroll sono limitati per ridurre i movimenti improvvisi.
- Funzioni precedenti mantenute: articoli multipli, pacchi multipli, stati, tracking, date, prezzi e sconti, coupon, documenti, ricerca, filtri, backup JSON e CSV.

DATI ESISTENTI
La chiave locale resta `imieiordini-v4` e il formato dati rimane compatibile. Aggiorna il file nella stessa origine/sito per mantenere gli ordini salvati nel browser. Prima di aggiornare, è comunque consigliato esportare un backup JSON.

INSTALLAZIONE
1. Estrai il pacchetto.
2. Carica `index.html` nel progetto GitHub Pages sostituendo il file principale precedente.
3. Conserva eventuali manifest, icone e service worker già presenti nel progetto.
4. Apri il sito con Safari su iPhone e verifica apertura, compilazione, scroll, Salva, Modifica e Backup.

TEST
Il JavaScript è stato verificato con il parser Node. Non è stato possibile eseguire un test interattivo su un iPhone fisico in questa sessione.
