# Landing Il Principe Pescatore — v3

## Aprire la pagina
Aprila da un server locale (Live Server in VS Code, oppure `npx serve .`). Online la pubblica Netlify dal repo a ogni push: `netlify.toml` copia solo `index.html`, `assets/` e `_headers`.

## Struttura
```
index.html
assets/css/style.css        stile (token in :root)
assets/js/main.bundle.js    build di src/main.js (GSAP, ScrollTrigger, Lenis)
assets/fonts/               font self-hosted (OFL): Young Serif per i titoli, Nunito per i testi
assets/img/pack/            i 6 pack ufficiali scontornati, 480 e 900 px di larghezza
assets/img/ricette/         i piatti ritagliati dalla padella di ogni pack (card delle ricette)
assets/img/                 logo, pergamena, planisfero, ritratto del Principe per la rotta
assets/video/               il video del galeone della hero (desktop e telefono) e il poster
src/main.js                 orchestrazione: hero, rotta, video, gamma
```

## Il video della hero
Il galeone al tramonto (clip del cliente, 8 s in loop, senza audio) è in `assets/video/`:
- `mare-galeone.mp4` (1920 px) per desktop, `mare-galeone-1280.mp4` per telefono (attributo `media` sul `<source>`);
- `mare-galeone-poster.webp`: il primo fotogramma, visibile finché il video non parte.

Ricodifica dalla clip originale:
```
ffmpeg -i originale.mp4 -an -c:v libx264 -preset veryfast -crf 26 -pix_fmt yuv420p -movflags +faststart -vf "scale=1920:-2" assets/video/mare-galeone.mp4
ffmpeg -i originale.mp4 -an -c:v libx264 -preset veryfast -crf 27 -pix_fmt yuv420p -movflags +faststart -vf "scale=1280:-2" assets/video/mare-galeone-1280.mp4
```
Sul mare galleggiano le sei buste (`.hero-pack`): emergono all'apertura (GSAP), poi ondeggiano in CSS; ognuna porta alla sua scheda (`#prodotto-...`). Con "riduci movimento" stanno ferme.

## Backup
La versione prima del video con le buste è sul branch `backup/prima-del-video-galeone` e online su `/home-2`.

## Modificare il JS
```
npm install
npm run build     # rigenera assets/js/main.bundle.js
npm run watch     # durante lo sviluppo
```
Non modificare a mano `main.bundle.js`: si modifica `src/main.js` e si rilancia la build.

## Testi e dati
- Pesi, porzioni e stato (congelato/cotte) vengono dai pack ufficiali.
- Le ricette vengono dal PED di dicembre: tempi e dosi sono di esempio, da confermare.
