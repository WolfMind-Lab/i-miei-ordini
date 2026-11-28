I MIEI ORDINI — VERSIONE 7 — ACCESSIBILITÀ IPHONE

Questa versione mantiene la struttura e le funzioni della V5 e applica correzioni mirate all'interfaccia del modulo ordine su iPhone.

MIGLIORAMENTI V7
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

CORREZIONE ZOOM / TASTIERA
- I campi input/select/textarea usano 16 px, soglia che evita lo zoom automatico al focus in Safari iOS.
- Il contenitore di scorrimento supporta pan verticale e pinch-to-zoom; non viene più limitato al solo pan verticale.
- La visibilità del campo attivo viene ricontrollata dopo il ridimensionamento della viewport della tastiera.
- La data odierna è generata in formato ISO locale YYYY-MM-DD.
- Cache service worker aggiornata per caricare i file della nuova versione.

Nota: nessun software può essere dichiarato privo di qualsiasi bug in assoluto. Il codice JavaScript è stato controllato sintatticamente; il comportamento reale di tastiera e pinch-zoom va verificato su Safari/iPhone dopo la pubblicazione.


## V8 — Prezzi completi nella scheda ordine
- Le schede nella schermata principale mostrano, per ciascun articolo, il prezzo unitario di riferimento barrato, il prezzo una tantum e il prezzo Iscriviti e risparmia, se registrati.
- Il totale effettivamente pagato resta in evidenza; il subtotale e gli sconti registrati sono mostrati separatamente.
- In Modifica ordine, inserire i due prezzi di acquisto nelle sezioni dei dettagli articolo. I dati già salvati restano compatibili; i nuovi campi sono facoltativi.


AGGIORNAMENTO V9 — MODALITÀ PREZZO E CHECKOUT AMAZON
- Nell'articolo seleziona la modalità effettivamente acquistata (una tantum oppure Iscriviti e risparmia); in vista viene mostrato solo quel prezzo, insieme al riferimento barrato.
- Inserisci subtotale, spese di importazione e le singole riduzioni del checkout. Il totale effettivamente pagato rimane un campo indipendente: non viene sostituito automaticamente dal calcolo teorico.
- Per lo sconto consegna non urgente, seleziona la modalità, inserisci la base dei prodotti idonei e usa “Calcola e registra”. Verifica sempre che il valore sia presente nel checkout.
- Dalla scheda ordine scarica “Riepilogo / ricevuta”; il documento è simulato, non fiscale, e può essere stampato/salvato come PDF.
- I dati precedenti restano sulla stessa chiave locale `imieiordini-v4`. Backup JSON consigliato prima dell'aggiornamento.
