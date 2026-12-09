# Filigrane reels RaphWash

Gabarit du filigrane standard à appliquer en bas des reels Instagram (vidéos 1080x1920).

## Contenu
- `overlay.html` — page HTML (1080x1920, fond transparent) avec le logo + une ligne de texte en dessous, calée précisément sous le mot "RaphWash" (pas sous l'icône, qui descend plus bas à cause des gouttes d'eau).
- `logo_tight.png` — logo RaphWash recadré au plus juste (sans marge transparente), nécessaire pour que le calage du texte reste correct.

## Utilisation
1. Remplacer `TAGLINE_PLACEHOLDER` dans `overlay.html` par le texte voulu (ex: "Nettoyage auto à domicile").
2. Rendre `overlay.html` en PNG transparent 1080x1920 via Playwright :
   ```js
   const { chromium } = require('playwright');
   const browser = await chromium.launch();
   const page = await browser.newPage({ viewport: { width: 1080, height: 1920 } });
   await page.goto('file://.../overlay.html');
   await page.screenshot({ path: 'overlay.png', omitBackground: true });
   ```
3. Incruster sur la vidéo avec ffmpeg :
   ```
   ffmpeg -i input.mov -i overlay.png -filter_complex "[0:v][1:v]overlay=0:0" -c:a copy -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p output.mp4
   ```

Si la vidéo n'est pas en 1080x1920, adapter `overlay.html` (dimensions `html,body`) et les positions en conséquence avant de régénérer le PNG.
