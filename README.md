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
assets/img/cucina/          Dal freezer alla tavola: padella ritagliata dal pack del pesce spada, piatto dal PED (post "Piatto pronto")
assets/img/                 logo, pergamena, planisfero, ritratto del Principe per la rotta
assets/video/               il video del galeone della hero (desktop e telefono) e il poster
src/main.js                 orchestrazione: hero, rotta del Principe, inclinazione delle buste al passaggio del mouse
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

## Sezioni
Hero (video e buste) · Il viaggio del Principe (carta inquadrata sui mari della rotta, da ovest a est: Cile, Atlantico, Italia, Oceano Indiano, Pacifico del Nord) · La gamma (buste col nome sul nastro) · Dal freezer alla tavola (busta, padella e piatto nei cerchi, sulla rotta tratteggiata) · Ricette (schede pergamena e nastro blu, come i post del PED) · Come riconoscerlo (busta a sinistra, quattro segni a destra) · Footer esteso (marchio, pagine, distribuzione). I riferimenti a Marca Bologna sono tolti per ora.
Tra le sezioni chiare il divisore è un tratto della rotta corallo da bordo a bordo, con il Principe al centro (`.rotta-divisore`). Nessuna sezione compare con lo scroll: le sole animazioni sono l'ingresso della hero, le buste che galleggiano e la rotta.

## Backup
- Prima della revisione del 4 dicembre: branch `backup/prima-revisione-4dic`; prima delle correzioni successive: `backup/revisione-4dic-v1`.
- Prima del video con le buste: branch `backup/prima-del-video-galeone`, online su `/home-2`.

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
