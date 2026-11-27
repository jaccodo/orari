# Orari

App (PWA) per segnare ogni giorno entrata e uscita di ogni dipendente, mattina e/o pomeriggio, oppure libero, ferie, permesso, malattia.

- **Calendario**: mese con domeniche e festivi in rosso; per ogni giorno chi c'era e le ore totali. Tocca il titolo (o pizzica, o Ctrl+rotella) per passare ad anno e anni.
- **Foglio del giorno**: per ogni dipendente stato, mattina entrata→uscita, pomeriggio entrata→uscita, ore di permesso, nota. "Copia da ieri" / "da 7 giorni prima". Frecce = salva e passa al giorno dopo.
- **Riepilogo**: ore, giorni lavorati, media, ore in domeniche e festivi, ferie, permessi, malattia, libero per dipendente; dettaglio giorno per giorno; "PDF del mese".
- **Dipendenti**: aggiungi, rinomina, togli (chi ha orari resta nello storico).

Report mensile per mail: script Apps Script `catalogo-app/backup-drive/Orari.gs` (non su GitHub), il 1° del mese verso le 6.

Dati: Firestore (stesso progetto delle altre app), collezioni `orari_giorni` (un documento per giorno `AAAA-MM-GG`, campo `r` = { idPersona: { s, me, mu, pe, pu, po, n } }),
`orari_persone` e `orari_impostazioni`. Accesso con Google, solo gli account abilitati nelle regole.

Prova sul PC: `node server.js` → http://localhost:5179/?prova (orari inventati, solo nel browser).
