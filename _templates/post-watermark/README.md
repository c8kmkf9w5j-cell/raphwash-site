# Filigrane photos Instagram RaphWash

Gabarit du petit encart "Plus qu'un lavage, une attention." à poser en bas, centré, sur les photos avant/après ou autres posts Instagram (format 1080x1350, 4:5).

## Contenu
- `overlay.html` — page HTML (1080x1350) avec la photo en fond (`object-fit:cover`) et l'encart texte centré en bas : fond noir arrondi, "PLUS QU'UN LAVAGE," en blanc, "UNE ATTENTION." en doré, police Anton.

## Utilisation
1. Remplacer `PHOTO_SRC_PLACEHOLDER` par le chemin de la photo à habiller.
2. Rendre en PNG via Playwright (viewport 1080x1350), puis envoyer directement — pas besoin de vidéo/ffmpeg ici, c'est une image fixe.

Ne pas confondre avec `_templates/reel-watermark/` qui sert pour les vidéos (logo + légende sous "RaphWash"), pas pour les photos.
