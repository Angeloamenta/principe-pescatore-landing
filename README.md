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
assets/video/               (da aggiungere) il video del mare della hero
src/main.js                 orchestrazione: hero, rotta, video, gamma
```

## Il video della hero
Metti due file in `assets/video/`:
- `mare-galeone.mp4` (H.264) e `mare-galeone.webm` (VP9), 10–20 secondi, in loop, **senza audio**, 1920×1080 al massimo, sotto i 6 MB.
- Facoltativo: un fotogramma come `assets/img/hero-mare.jpg` e l'attributo `poster="assets/img/hero-mare.jpg"` sul `<video>`.

Finché i file mancano resta lo sfondo di attesa (blu con il planisfero in filigrana) e la nota "Qui va il video". Il video compare solo quando parte davvero; con "riduci movimento" attivo resta fermo sul primo fotogramma. Il bottone in basso a destra lo ferma e lo fa ripartire.

Per comprimerlo:
```
ffmpeg -i originale.mov -an -vf "scale=1920:-2" -c:v libx264 -crf 26 -preset slow -movflags +faststart assets/video/mare-galeone.mp4
ffmpeg -i originale.mov -an -vf "scale=1920:-2" -c:v libvpx-vp9 -crf 36 -b:v 0 assets/video/mare-galeone.webm
```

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
