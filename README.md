# Coach Échecs

**Jouer en ligne : https://rafedeo-hash.github.io/coach-echecs/**

Coach d'échecs en français qui tourne **entièrement dans le navigateur** : Stockfish 10
(local, WebAssembly) est embarqué dans chaque page. Aucune donnée ne quitte l'appareil,
aucun compte, aucun serveur à installer.

## Pages

| Page | Contenu |
|---|---|
| [index.html](https://rafedeo-hash.github.io/coach-echecs/) | Choix de la version à jouer (v0.1 → v2.1) |
| [guide.html](https://rafedeo-hash.github.io/coach-echecs/guide.html) | Guide pour jouer, en 11 étapes |
| [jeu.html](https://rafedeo-hash.github.io/coach-echecs/jeu.html) | Application v2.1 (la plus complète) |
| `versions/v2.1.html` | Version v2.1 seule (même code) |
| `versions/v0.1.html` … | Les 17 jalons, jouables tels quels |

## Fonctions (v2.1)

- **Entraînement guidé** : séance du jour (erreurs, quiz, finale, devine le coup), rejeu des
  erreurs, puzzles et finales guidées sur un plateau intégré.
- **Devine le coup** : suggestion masquée pendant le coup, puis verdict noté avec l'écart en pions.
- **Quiz d'ouvertures** : théorie générée depuis les ouvertures de l'app, suivi par ouverture,
  raccourcis clavier 1/2/3.
- **Progression et profils** : série de jours, précision, compteurs ; plusieurs profils locaux
  séparés (mémoire, bibliothèque, progression, quiz).
- **Bibliothèque** : archivage automatique des parties, filtres, recherche, relecture, export PGN.
- **Horloge** : cadences prêtes, incrément, drapeau et blocage des coups.
- **Mode examen, coach vocal, contraste renforcé** : réglages mémorisés.
- **Motifs expliqués** : fourchette, clouage, mat du couloir, sacrifice, pièce en prise… pour chaque coup.
- **Export de fiche** : résumé de progression téléchargeable, sans envoi réseau.
- **Mat prioritaire** : dès qu'un mat est trouvé, il passe devant tous les autres coups, même si
  « Gagner le plus vite possible » est décoché. À longueur égale, la ligne la moins sacrificielle gagne.
- **Suggestion express** : analyse vivante écourtée (0,7 à 2,3 s selon le niveau), coup affiché
  dès la profondeur 12 puis verrouillé ; il ne change que si un autre coup est nettement meilleur.
- **Flèches** : une flèche verte montre le coup conseillé quand c'est au joueur de jouer ; la
  flèche bleue rappelle ton dernier coup. Masquage automatique pendant le tour du bot, en examen,
  en mode « Devine le coup » et en relecture.
- **Annonce du coup proposé** : réglage indépendant pour couper la lecture vocale de la suggestion
  tout en gardant le coach vocal pour les verdicts et les indices.
- **Moteur** : profondeur 40 en « Maximum + », table de hachage 128 Mo, 5 niveaux d'analyse.
- **Mat en N** : objectif de 1 à 10 coups ; le moteur cherche le mat forcé, l'affiche et le joue.
  La ligne est **vérifiée** en la rejouant jusqu'à l'échec et mat réel, pas seulement évaluée.
- **Mat le plus court** : dès qu'un mat existe, coach et bot jouent la ligne la plus rapide,
  quel que soit le réglage « Gagner le plus vite possible » ; les mats de même longueur sont
  départagés par le nombre de sacrifices.
- **Test de puissance** : mesure profondeur, nœuds/s et compare le profil v1.7 (d14) au v1.8 (d40).
- **Coach** : suggestion du meilleur coup, notes (★ ! ?! ? ??), flèches du dernier coup et du conseil, barre d'évaluation, précision.
- **Ouvertures** : une théorie choisie pour les Blancs et pour les Noirs ; le bot la suit, le coach la conseille.
  Index illustré avec mini-échiquiers, descriptions et variantes.
- **Styles** : gagner vite, attaquer, éviter les sacrifices, garder les dames, éviter la nulle —
  bornés par la tolérance du niveau, jamais au détriment de la position.
- **Paliers Elo** : 800 → 2800 (curseur jusqu'à 3000), six niveaux de bot jusqu'à « Maximum ».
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
