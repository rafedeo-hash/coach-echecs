# Coach Échecs

**Jouer en ligne : https://rafedeo-hash.github.io/coach-echecs/**

Coach d'échecs en français qui tourne **entièrement dans le navigateur** : Stockfish 10
(local, WebAssembly) est embarqué dans chaque page. Aucune donnée ne quitte l'appareil,
aucun compte, aucun serveur à installer.

## Pages

| Page | Contenu |
|---|---|
| [index.html](https://rafedeo-hash.github.io/coach-echecs/) | Choix de la version à jouer (v0.1 → v1.7) |
| [guide.html](https://rafedeo-hash.github.io/coach-echecs/guide.html) | Guide pour jouer, en 10 étapes |
| [jeu.html](https://rafedeo-hash.github.io/coach-echecs/jeu.html) | Application v1.7 (la plus complète) |
| `versions/v1.7.html` | Version v1.7 seule (même code) |
| `versions/v0.1.html` … | Les 12 jalons, jouables tels quels |

## Fonctions (v1.7)

- **Coach** : suggestion du meilleur coup, notes (★ ! ?! ? ??), flèches, barre d'évaluation, précision.
- **Ouvertures** : une théorie choisie pour les Blancs et pour les Noirs ; le bot la suit, le coach la conseille.
  Index illustré avec mini-échiquiers, descriptions et variantes.
- **Styles** : gagner vite, attaquer, éviter les sacrifices, garder les dames, éviter la nulle —
  bornés par la tolérance du niveau, jamais au détriment de la position.
- **Paliers Elo** : 800 → 2800 (curseur jusqu'à 3000), cinq niveaux de bot dont « Maître ».
- **Plateau personnalisable** : 4 thèmes, coordonnées, dernier coup, points des coups légaux.
- **Mémoire locale** : chaque partie nourrit un profil (ouvertures, phases faibles, gaffes), stocké dans le navigateur.
- **Import / analyse / partage** : PGN, FEN, partie chess.com terminée, revue complète, lien de position.

## Bon usage

L'app est un outil d'analyse et d'entraînement. Utiliser une assistance moteur pendant une
partie en ligne contre un humain est de la triche : l'app ne le propose pas et ne le fera pas.

## Technique

HTML autonome (CSS + JS + chess.js 0.10.3 + Stockfish 10 WASM en ligne), sans dépendance ni build.
Servir en HTTP(S) : ouvrir un fichier en `file://` empêche le moteur de démarrer.

Le dossier hors ligne (`Coach Echecs/`) contient le lanceur Windows, un petit serveur local
et les mêmes versions ; il reste distribué en zip.
