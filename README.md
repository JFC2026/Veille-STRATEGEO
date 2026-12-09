# Veille stratégique et géopolitique STRATEGEO

Plateforme de veille sur l'actualité internationale, africaine et ivoirienne : événements classés par criticité, risques et opportunités, signaux faibles, briefing quotidien exportable en PDF (deux pages au plus).

- Mise à jour automatique trois fois par jour, à 6h00, 12h00 et 18h00 (heure d'Abidjan). Seul le fichier `data/veille.json` change d'une édition à l'autre.
- Application installable (PWA) et consultable hors ligne : la dernière édition reste disponible sans connexion.
- Bouton « Télécharger l'application » : copie autonome en un seul fichier HTML, avec l'édition embarquée.

Structure : `index.html` (application), `data/veille.json` (édition courante et historique de l'indice de tension), `lib/jspdf.umd.min.js` (génération du PDF), `sw.js` et `manifest.webmanifest` (fonctionnement hors ligne).

Développé par STRATEGEO · strategeo-ci.com
