# NNN · No Nut Norway

Sito statico (GitHub Pages) con dati in tempo reale su Firebase Realtime Database. Nessun token GitHub, nessuna chiave da inserire.

## File nella repo (root)
- `index.html`
- `logo.png` (già presente)
- `samustudente.html` (arriverà dopo)
- `data.json` e `tickets/` non servono più: puoi cancellarli.

## Regole Firebase (una volta sola)
Firebase → Realtime Database → **Regole**. Dentro `"rules": { ... }` aggiungi questi due nodi, lasciando intatti gli altri che hai già, e premi **Pubblica**:

```json
"nnn":       { ".read": true, ".write": true },
"nnn_files": { ".read": true, ".write": true }
```

Al primo caricamento il sito crea da solo i dati iniziali (voli, Airbnb, valigia, link, mappa, playlist).

## Dove stanno i dati
- `nnn/` — prenotazioni, valigia, chi porta cosa, link, foto profilo, mappa, playlist
- `nnn_files/` — biglietti caricati, cifrati nel browser (AES-256-GCM) con la password del gruppo

## Note
- Chiunque abbia l'URL del database può scrivere nei nodi `nnn` e `nnn_files`: va bene per un gruppo di amici, non per dati sensibili.
- La password `despa` protegge solo l'apertura dei biglietti. Essendo corta, regge contro i curiosi ma non contro un attacco a tentativi.
- I file caricati possono pesare al massimo 4 MB.
