# NNN · No Nut Norway

Sito statico per GitHub Pages. I dati vivono in `data.json` e il sito li modifica da solo tramite le API di GitHub.

## File da mettere nella repo (root)
- `index.html`
- `data.json`
- `logo.png` (già presente)
- `samustudente.html` (la pagina arriverà dopo; il bottone già punta lì)

## Attivare Pages
Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / root.
Il sito sarà su `https://lucaremix.github.io/nnn/`.

## Prima configurazione (una volta sola, la fai tu)
1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate.
2. *Repository access*: **Only select repositories** → `nnn`.
3. *Permissions* → Repository permissions → **Contents: Read and write**.
4. Apri il sito, premi **🔒 Sblocca**, incolla il token e scrivi la password (`despa`).
   Il token viene cifrato con la password e salvato in `data.json`. Dopo di questo gli amici inseriscono solo la password.

## Come funziona la sicurezza
- Senza password si vede il sito ma non si può modificare né aprire i file.
- I biglietti caricati sono cifrati nel browser (AES-256-GCM) prima di finire in `tickets/`.
- Una password corta si può indovinare a tentativi da chi ha il link e scarica `data.json`. Il token è limitato a questa repo, quindi il danno massimo è la modifica di questo sito.
- Non committare mai il token in chiaro.

## Funzioni
Countdown, prenotazioni con upload, mappa My Maps, meteo (Open-Meteo), Kp aurora (NOAA), luce solare calcolata, valigia per persona, chi porta cosa, playlist Spotify, link utili.
