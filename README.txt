I MIEI ORDINI — VERSIONE 5

Cosa cambia nel modulo ordine
- Modale mobile a schermo intero, con una sola area di scorrimento.
- Intestazione e pulsanti Salva/Annulla restano fermi.
- Riepilogo rapido del totale, negozio e data.
- Prezzi e sconti raccolti in una sezione facoltativa.
- Articoli, spedizioni e offerte/documenti in sezioni apribili.
- Nei singoli articoli e pacchi, i dettagli avanzati sono richiudibili.
- Campi e funzioni della V4 mantenuti: articoli multipli, pacchi multipli, stati, tracking, date, sconti, coupon, ricevute, ricerca, filtri, esportazione/importazione JSON e CSV.

AGGIORNAMENTO SENZA PERDERE I DATI
La versione mantiene la chiave locale `imieiordini-v4` e il formato dei dati della V4. Se aggiorni il file nella stessa origine/sito (ad esempio lo stesso GitHub Pages), gli ordini già salvati nel browser restano disponibili. Prima di sostituire il file, esporta comunque un backup JSON.

INSTALLAZIONE / TEST
1. Scarica `index.html` dal pacchetto.
2. Nel progetto pubblicato, sostituisci il vecchio file HTML principale con questo, rinominandolo `index.html`.
3. Non eliminare gli eventuali file PWA già presenti (manifest, icone e service worker).
4. Apri il sito su Safari iPhone e prova Nuovo ordine, Modifica, aggiunta articolo/pacco, Salva e Backup.

Nota: la prova automatica su un dispositivo iPhone fisico non è stata eseguita in questa sessione. Il JavaScript è stato controllato con il parser Node.
