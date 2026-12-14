# AgriEDEV_SIM — Marchés & Clusters

Système d'information de marché spatialisé : 5 clusters, 5 marchés régionaux, 20 sites de vente, 100 magasins et 3 réseaux de flux.

Application web progressive (PWA) Offline-First d'E-DEVELOPMENT S.A.S., préparée pour les séminaires pratiques de formation.

**Adresse publique (GitHub Pages) :** https://codekouassi-cpu.github.io/agriedev-sim/

## Installer sur un smartphone

1. Ouvrir l'adresse ci-dessus une première fois avec une connexion Internet (Chrome sur Android, Safari sur iPhone).
2. Menu du navigateur > « Installer l'application » ou « Ajouter à l'écran d'accueil ».
3. L'icône apparaît sur l'écran d'accueil ; l'application s'ouvre en plein écran.

## Tester le hors ligne

1. Après la première ouverture connectée, activer le mode avion.
2. Rouvrir l'application : toutes les interfaces doivent s'afficher.
3. Sur la carte, choisir le fond « Hors Ligne » (moteur Canvas) : les fonds Google, Esri, CartoDB ou OpenTopoMap demandent du réseau.

Les saisies sont enregistrées dans le navigateur de chaque appareil (localStorage). Deux appareils ne partagent pas leurs données. Le bouton « Réinitialiser les données de démonstration » (bandeau jaune en haut) remet l'application à son état initial sur l'appareil.

## Mettre à jour l'application

1. Remplacer `index.html` (ou modifier le fichier) puis pousser sur la branche `main`.
2. Si des classes Tailwind nouvelles sont utilisées, régénérer `assets/app.css` (Tailwind CLI 3.4, couleurs edev).
3. Changer la valeur `CACHE` dans `sw.js` pour que les appareils reçoivent la nouvelle version : un message « Nouvelle version disponible — Recharger » s'affiche alors.

Le workflow `.github/workflows/pages.yml` publie automatiquement le site à chaque envoi sur `main`.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Application (logique métier inchangée) |
| `assets/app.css` | Tailwind CSS compilé localement (remplace cdn.tailwindcss.com) |
| `assets/vendor/leaflet/` | Leaflet 1.9.4 (BSD-2-Clause) |
| `assets/fonts/` | Police Inter auto-hébergée (SIL OFL 1.1) |
| `manifest.webmanifest`, `icons/` | Installation PWA |
| `sw.js` | Service worker : cache hors ligne, tuiles externes jamais mises en cache |

Également publiable tel quel sur Netlify Drop (https://app.netlify.com/drop) ou Cloudflare Pages en glissant le dossier.
