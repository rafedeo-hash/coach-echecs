# Coach Échecs — versions et correctifs

Version actuelle : **v2.1** (12 décembre 2026)

Chantier : 26 novembre – 1er décembre 2026.
Ce document reconstitue les jalons du projet et regroupe les correctifs par catégorie.
Les numéros sont des **jalons de développement**, pas des tags Git : le dossier n'est pas
versionné avec Git. L'ordre reflète les étapes de construction de l'application.

Convention : `v0.x` = prototype et construction, `v1.x` = versions diffusables. Un incrément
de version mineure correspond à un lot de fonctionnalités ; les correctifs d'un lot sont
listés dans la section 3 avec leur cause et le fichier concerné.

---

## 1. Vue d'ensemble des versions

| Version | Thème | Apports principaux |
|---|---|---|
| **v0.1** | Prototype | Échiquier, glisser-déposer, coups légaux, promotion, échec/mat, Stockfish 10 WASM embarqué, barre d'évaluation, flèches, MultiPV. |
| **v0.2** | Analyse & coach | Notes en direct (★, !, ?!, ?, ??), badges sur l'échiquier, précision, graphique d'évaluation, revue complète d'une partie, suggestions adaptées à l'Elo, options de style. |
| **v0.3** | Import & partage | PGN et FEN, import de la dernière partie chess.com terminée, liens de partage (position / partie), copie et téléchargement du PGN, résumé d'analyse. |
| **v0.4** | Bot & confort | Mode 1 contre 1, bot à 4 niveaux, adaptation du bot à l'Elo, sons synthétisés, reprise automatique de la session, réglages persistants. |
| **v1.0** | Lancement Windows | Petit serveur local, lanceur `.bat`/`.ps1`, détection et réutilisation du port, dossier prêt à envoyer. |
| **v1.1** | Correctifs de lancement | Serveur sans droits administrateur, écran d'aide si `index.html` est ouvert directement, guide SmartScreen / Smart App Control. |
| **v1.2** | PWA & diffusion | Manifest, service worker, icônes, dossier `Coach Echecs`, `Coach-Echecs.zip`, script `pack.ps1`. |
| **v1.3** | Pièces & performance | Pièces SVG intégrées (cburnett), une seule couche par pièce, zéro requête réseau, glisser-déposer sans reconstruction de l'échiquier. |
| **v1.4** | Bot vivant | Commentaires en français (accueil, qualité des coups, échec, mat), réglage on/off, persistance. |
| **v1.5** | Mémoire de jeu | Apprentissage local : chaque partie contre le bot est mémorisée, profil d'ouverture et de phase faible, coach et bot adaptés, historique et remise à zéro. |
| **v1.6** | Documentation | Version affichée dans l'app, `VERSIONS.md`, mise à jour du README et du mode d'emploi. |
| **v1.7** | Ouvertures & Elo | Ouverture choisie pour chaque couleur, index illustré (diagrammes, descriptions, variantes), plateau personnalisable (thèmes, coordonnées, dernier coup), styles fiables, paliers Elo jusqu'à 3000 et bot Maître. |
| **v1.8** | Moteur & mat en N | Objectif de mat de 1 à 10 coups, mat le plus court vérifié par échec et mat réel, profondeur 40, table de hachage 128 Mo, bot Maximum et test de puissance intégré. |
| **v1.9** | Suggestions express | Analyse vivante écourtée et coup verrouillé : suggestion en moins d'une seconde. Une seule flèche bleue pour ton dernier coup, plus aucune flèche du moteur. Clic sur l'échiquier : le moteur se libère avant le coup. |
| **v1.10** | Mat prioritaire | Dès qu'un mat est trouvé, il passe devant tous les autres coups. Le mat le plus court est toujours joué, même sans l'option « Gagner le plus vite possible » ; à longueur égale, la ligne la moins sacrificielle est choisie. |
| **v2.0** | Entraînement total | Séance du jour adaptative, devine le coup avec verdict, rejeu des erreurs, puzzles, finales guidées, quiz d'ouvertures, progression et série, profils locaux, bibliothèque de parties et export PGN, horloge, mode examen, coach vocal, motifs expliqués, export de fiche. |
| **v2.1** | Flèche conseillée & voix réglable | Flèche verte du coup conseillé quand c'est au joueur de jouer, flèche bleue du dernier coup conservée, réglage « Annonce du coup proposé » pour couper la voix sur la suggestion, flèches masquées en examen, devine le coup et relecture. |

---

## 2. Détail par version

### v0.1 — Prototype jouable
- Plateau 8×8 responsive, orientation blancs/noirs.
- Saisie des coups au clic et au glisser-déposer, surlignage des cases légales.
- Détection de l'échec, du mat, du pat et des nulles.
- Promotion avec choix dame / tour / fou / cavalier.
- Stockfish 10 compilé en WebAssembly, embarqué en base64 et lancé dans un Web Worker via un Blob.
- Barre d'évaluation, flèches des meilleures lignes, analyse MultiPV.

### v0.2 — Analyse et coach
- Classification de chaque demi-coup : brillant, meilleur, excellent, bon, imprécision, erreur, gaffe.
- Badges de qualité sur la case d'arrivée et dans la liste des coups ; les « bons » coups restent sans badge pour garder l'échiquier lisible.
- Précision par camp, graphique d'évaluation, revue de la partie entière avec progression.
- Curseur Elo 400–2400 : les suggestions restent gagnantes mais deviennent plus simples à bas niveau.
- Quatre niveaux de précision (Simple, Solide, Précis, Parfait) et options de style (gagner vite, attaquer, éviter les sacrifices, garder les dames, éviter la nulle).

### v0.3 — Import et partage
- Import PGN complet et position FEN.
- Récupération de la dernière partie terminée d'un joueur chess.com via son API publique (aucun accès à une partie en cours).
- Liens `#fen=` / `#pgn=` : la position ou la partie s'ouvre directement dans l'app.
- Copie / téléchargement du PGN et résumé d'analyse prêt à envoyer.

### v0.4 — Bot et confort
- Mode **1 contre 1** : deux joueurs sur le même écran, le coach souffle à chaque tour.
- Mode **contre le moteur** : le joueur a les Blancs, le bot répond avec 4 niveaux (Débutant, Facile, Club, Fort).
- Le bot suit le curseur Elo quand « Adapter à mon niveau Elo » est actif.
- Sons synthétisés (coup, prise, échec, mat), coupables via un réglage.
- Reprise automatique de la dernière partie et des préférences.

### v1.0 — Lancement Windows
- Serveur statique local en PowerShell pour servir l'app hors `file://`.
- Lanceur qui démarre le serveur puis ouvre le navigateur.
- Détection du port occupé et réutilisation d'un serveur Coach déjà lancé.

### v1.1 — Correctifs de lancement
- Remplacement de `HttpListener` (réservation d'URL, droits administrateur) par un `TcpListener` en boucle locale.
- Écran plein page explicatif si `index.html` est ouvert directement : renvoi vers le lanceur.
- Documentation SmartScreen et Smart App Control (débloquer le fichier, exécuter quand même).
- Prise en charge des chemins accentués et des espaces.

### v1.2 — PWA et diffusion
- `manifest.webmanifest`, `sw.js`, icônes : installation en application.
- Dossier **Coach Echecs** autonome + **Coach-Echecs.zip** avec le dossier à la racine.
- `pack.ps1` régénère le build, le dossier de diffusion, le zip et éventuellement `partage/`.
- Cache du service worker incrémenté (`coach-echecs-v2`).

### v1.3 — Pièces et performance
- Pièces « cburnett » intégrées dans le HTML sous forme de `<symbol>` SVG (licence CC BY-SA 3.0).
- Une seule couche par pièce : plus de glyphe Unicode sous une image distante.
- Zéro requête vers `lichess1.org` ; l'app est réellement hors ligne.
- Le surlignage au début d'un glisser ne reconstruit plus tout l'échiquier : plus de pièce fantôme ni de double rendu.

### v1.4 — Bot vivant
- Le bot parle pendant la partie : accueil, « à toi », réaction à la qualité du coup, échec, mat.
- Une seule zone de parole, pas d'empilement de messages ; une phrase n'est pas répétée deux fois de suite.
- Réglage « Commentaires du bot » persistant.
- Les commentaires restent locaux et indépendants du moteur d'analyse.

### v1.5 — Mémoire de jeu (apprentissage local)
- Chaque partie terminée contre le moteur est enregistrée dans `localStorage` : coups, notes par demi-coup, résultat, ouverture, niveau du bot.
- Les parties de 1 contre 1 et les parties importées sont conservées ou exclues selon le cas : seules les parties jouées contre le bot alimentent le profil personnel.
- Profil calculé : victoires/défaites/nulles, précision moyenne, taux de gaffes, ouverture favorite, phase la plus fragile, forme récente.
- Adaptation du coach : tolérance resserrée de 20 % si les gaffes sont fréquentes, un peu plus de marge si les coups sont propres.
- Adaptation du bot : par paliers de 3 résultats identiques, décalage de ±100 Elo (plafonné à ±400), appliqué au niveau du bot.
- Accueil du bot personnalisé : ouverture favorite et point faible mémorisés.
- Carte « Mémoire de jeu » : statistiques, détail des 12 dernières parties, remise à zéro.
- Toutes les données restent sur l'ordinateur ; aucun envoi réseau.

### v1.6 — Documentation
- Numéro de version affiché dans l'en-tête.
- Ce fichier `VERSIONS.md` et section « Versions et correctifs » dans le README.
- Mode d'emploi mis à jour (mémoire locale, commentaires, pièces hors ligne).
- Habillage HUD retravaillé : barre d'état, bandeau de trait, cartes, interrupteurs,
  barre d'évaluation, sélecteur de versions et page d'accueil.

### v1.7 — Ouvertures et paliers Elo
- Choix d'une ouverture pour les Blancs et pour les Noirs, avant la partie.
- Le bot suit la théorie choisie tant que la position en est un préfixe, sans calcul.
- Le coach met le coup théorique en tête de ses suggestions (flèche et note).
- Index illustré des ouvertures : mini-échiquier SVG, description, ligne principale
  et variante, bouton pour choisir la couleur.
- Plateau personnalisable : 4 thèmes (classique, bois, océan, ardoise), coordonnées,
  dernier coup surligné et points des coups légaux activables.
- Dossier `Coach-Echecs-Site/` prêt à héberger : page d'accueil = choix des versions,
  application dans `jeu.html`, guide dans `guide.html`, instructions de publication incluses.
- **Site public (GitHub Pages)** : https://rafedeo-hash.github.io/coach-echecs/ —
  les 15 versions et le guide se jouent en ligne, sans rien télécharger.
- Styles de jeu fiabilisés : bonus plafonnés à la tolérance du niveau, position saine
  jamais sacrifiée, sacrifices évités sauf nécessité.
- Paliers Elo cliquables (Débutant → Grand maître), curseur étendu jusqu'à 3000.
- Nouveau niveau de bot « Maître » (skill 20, profondeur 14).

### v1.8 — Moteur maximum et mat en N
- **Mat en N coups** : objectif de 1 à 10 coups choisi dans les réglages. Le moteur lance une
  recherche de mat (`go mate`) et affiche le mat forcé sous le coup suggéré.
- **Mat vérifié** : une ligne annoncée « mat » est rejouée coup par coup avec chess.js ; elle n'est
  déclarée vérifiée que si la position finale est réellement un échec et mat.
- **Mat le plus court toujours joué** : dès qu'un mat existe, le coach et le bot prennent la ligne
  la plus rapide (plus de dépendance au style « gagner vite »).
- **Puissance de calcul** : niveau « Maximum + » (profondeur 40, 30 s), table de hachage portée
  de 64 à 128 Mo, temps de recherche du bot respecté sur les niveaux forts.
- **Bot « Maximum »** : skill 20, profondeur 24, 9 s par coup.
- **Test de puissance intégré** : mesure la profondeur, les nœuds/s et le score sur trois positions,
  avec comparaison directe ancien profil (d14) / nouveau (d40) et vérification d'un mat en 1.

### v1.10 — Mat prioritaire
- **Priorité absolue au mat** : dès qu'une ligne de mat est trouvée, elle passe devant l'ouverture
  théorique, le style et les préférences de sacrifice. Le coach ne peut plus conseiller un autre
  coup quand un mat existe.
- **Toujours le plus court** : le mat en 1 passe devant le mat en 2, etc., que l'option
  « Gagner le plus vite possible » soit cochée ou non. L'option ne sert plus qu'aux positions
  sans mat.
- **Moins de coups brillants** : entre deux mats de même longueur, la ligne qui contient le moins
  de sacrifices est choisie (puis l'ordre du moteur). Objectif : mater sans détour spectaculaire.
- **Bot aligné** : quand le moteur du bot trouve un mat, il joue lui aussi la ligne la plus courte
  et la moins sacrificielle.
- **Vérification conservée** : la ligne affichée reste rejouée avec chess.js et n'est déclarée
  « vérifiée » que si la position finale est un véritable échec et mat.

### v2.1 — Flèche du coup conseillé et voix réglable
- **Flèche verte** : quand c'est au joueur de jouer, une flèche verte relie le départ et l'arrivée
  du coup conseillé. Elle disparaît pendant le tour du bot, en mode examen, en mode « Devine le
  coup » et lors de la relecture d'un coup précédent.
- **Flèche bleue conservée** : le dernier coup du joueur garde sa flèche bleue, même après la
  réponse du bot.
- **Annonce du coup proposé** : nouveau réglage indépendant du coach vocal. Décoché, il coupe
  uniquement la lecture vocale de la suggestion ; les verdicts, indices et finales restent lus.
- **Réglage unique** : l'interrupteur « Flèches sur l'échiquier » masque les deux flèches d'un
  seul geste.
- **Page figée** : `versions/v2.1.html` est autonome (CSS et JS intégrés) et sert de référence
  pour cette version ; `versions/v2.0.html` reste inchangée.

### v2.0 — Entraînement total
- **Séance du jour** : un tableau de bord réunit les erreurs à rejouer, le quiz d'ouverture, la
  finale guidée et les défis du jour. La séance s'adapte à la progression et aux parties
  enregistrées ; un jeu de secours prend le relais quand l'historique est encore vide.
- **Devine le coup** : la suggestion est masquée pendant que tu joues. Après ton coup, le coach
  compare avec le meilleur coup, affiche l'écart en pions et un verdict (meilleur, bon,
  imprécision, erreur, gaffe).
- **Rejeu des erreurs** : les positions où tu as lâché le meilleur coup sont rejouées sur un
  plateau d'entraînement intégré, avec indice, révélation et correction.
- **Puzzles et finales guidées** : mats en 1, finales roi + pion, dame ou tour contre roi, avec
  objectif clair et défense du moteur. Les réussites alimentent la progression.
- **Quiz d'ouvertures** : questions de théorie générées depuis les ouvertures de l'app, suivi
  par ouverture (vues, réussites, série) et raccourcis clavier 1/2/3.
- **Progression et profils** : série de jours, parties mémorisées, précision moyenne, compteurs
  d'exercices. Plusieurs profils locaux gardent chacun leur mémoire, leur bibliothèque, leur
  progression et leur quiz ; les réglages d'échiquier restent communs.
- **Bibliothèque de parties** : archivage automatique des parties terminées, filtres
  (victoires, défaites, nulles, inachevées), recherche, relecture dans l'analyseur, copie et
  export PGN, suppression.
- **Horloge** : cadences prêtes (3+2, 5+3, 10+0, etc.), incrément, drapeau et blocage des coups
  quand le temps est écoulé ; remise à zéro à chaque nouvelle partie.
- **Mode examen** : masque le coup suggéré, les lignes, l'évaluation et les motifs pour
  s'entraîner sans indice. Un bandeau permet de quitter le mode.
- **Coach vocal et contraste** : lecture du coup suggéré à voix haute (synthèse vocale du
  navigateur) et thème à contraste renforcé, tous deux mémorisés.
- **Motifs expliqués** : chaque coup de la liste reçoit un motif (fourchette, clouage, mat du
  couloir, sacrifice, pièce en prise…) et une explication en français ; le coup sélectionné
  affiche son idée sous l'échiquier.
- **Export de fiche** : téléchargement d'un résumé de progression lisible, sans envoi réseau.
- **Page figée** : `versions/v2.0.html` est autonome (CSS et JS intégrés) et sert de référence
  pour cette version.

### v1.9 — Suggestions express et flèche personnelle
- **Analyse vivante plus rapide** : le budget passe de 8–30 s à 1,5–2,3 s selon le niveau.
  La suggestion apparaît dès la profondeur 12 (environ 0,3–0,7 s) au lieu d'attendre la fin.
- **Coup verrouillé** : une fois fiable, le coup conseillé ne change plus pendant que le moteur
  affine ; il n'est remplacé que si un autre coup devient nettement meilleur (> 25 centipions)
  ou si un mat apparaît.
- **Zéro flèche moteur** : la couche SVG ne contient plus qu'une flèche bleue, celle de ton
  dernier coup. Les lignes du moteur restent dans le panneau, plus sur l'échiquier.
- **Moins de nœuds** : la flèche n'est reconstruite que si elle change (au lieu de l'être à chaque
  information du moteur), et le panneau est vidé dès qu'une nouvelle position est analysée.
- **Réactivité** : un clic sur l'échiquier envoie `stop` au moteur avant le coup ; l'analyse
  suivante démarre sans attendre la fin de la précédente.
- **Tour du bot** : aucune analyse n'est lancée pendant qu'il réfléchit (moins de calcul inutile,
  pas de coup du bot dévoilé) ; l'analyse reprend dès qu'il a joué.

---

## 3. Versions jouables

Toutes les versions décrites ci-dessus sont **jouables** dans l'application livrée.

- **Dans l'app** : bouton « 🗂 Versions jouables » en haut de la page, ou carte
  « Versions & correctifs » → lien vers le sélecteur.
- **Sélecteur** : `Versions.html` liste v0.1 → v2.1 avec le thème et les fonctions de chaque
  version. Un clic ouvre la version choisie.
- **Retour** : chaque page de version affiche en bas à gauche un badge
  « vX.Y · changer de version ».

### Comment les versions sont reconstituées

Le dossier n'a pas d'historique Git : il n'existe pas de copies figées du code à chaque étape.
Chaque version est donc **reconstruite depuis la source actuelle** (`src/app.html`) en désactivant
les fonctions apparues après elle. Les pages sont générées par `build-versions.ps1` à partir de
`versions.json`. Depuis v1.10, chaque nouvelle version majeure est en plus **figée telle quelle**
dans `versions/` (CSS et JS intégrés) pour rester jouable à l'identique :

| Version | Fonctions actives |
|---|---|
| v0.1 | échiquier, moteur, évaluation, flèches, MultiPV |
| v0.2 | + notes et badges, précision, revue, coach Elo, styles |
| v0.3 | + import PGN/FEN/chess.com, partage |
| v0.4 → v1.3 | + bot, sons, reprise (les jalons v1.x portent sur le lancement, la diffusion et le rendu) |
| v1.4 | + commentaires du bot |
| v1.5 | + mémoire de jeu |
| v1.6 | + carte des versions |
| v1.7 | + ouvertures choisies et index illustré, paliers Elo 3000 |
| v1.8 | + mat en N vérifié, profondeur 40, hash 128, bot Maximum, test de puissance |
| v1.9 | + suggestion verrouillée, analyse écourtée, flèche du joueur uniquement |
| v1.10 | + mat prioritaire, le plus court et le moins sacrificiel d'abord |
| v2.0 | + séance du jour, devine le coup, erreurs, puzzles, finales, quiz, profils, bibliothèque, horloge, examen, vocal, motifs, export |
| v2.1 | + flèche verte du coup conseillé côté joueur, annonce vocale de la suggestion réglable |

Ce ne sont pas des archives historiques octet pour octet : ce sont des **versions
fonctionnelles** qui permettent de rejouer l'évolution de l'app. L'échiquier et le moteur sont
identiques partout.

### Points communs

- Même adresse locale : les versions **partagent les réglages et la mémoire de jeu**.
- Chaque page est autonome (HTML + chess.js + Stockfish embarqués, ~1 Mo).
- Le sélecteur et les versions sont inclus dans `Coach-Echecs.zip`, sous `Coach Echecs/`.

> Pour lancer une version, utilise toujours le serveur local (`Lancer Coach Echecs.bat`) :
> le moteur WebAssembly ne démarre pas en ouvrant un fichier par double-clic.

---

## 4. Correctifs, par catégorie

### 4.1 Lancement et compatibilité Windows

| Problème | Cause | Correctif |
|---|---|---|
| Le serveur ne démarrait pas sans droits administrateur | `HttpListener` exige une réservation d'URL | Passage à un `TcpListener` en boucle locale, sans réservation ni admin |
| « Le port est déjà utilisé » au deuxième lancement | Serveur précédent encore actif | Le lanceur balaie 8765–8774 et réutilise un serveur Coach existant |
| Page blanche ou moteur absent en double-cliquant `index.html` | Le moteur a besoin du serveur local (port, worker, wasm) | Écran d'avertissement plein page qui renvoie vers le lanceur |
| Windows bloque le `.bat` ou les scripts | SmartScreen / Smart App Control | Guide : débloquer le fichier, « Exécuter quand même », désactiver Smart App Control si nécessaire |
| Chemin avec accents ou espaces | Décodage d'URL incomplet | Serveur `TcpListener` testé avec un dossier accentué et des espaces |

### 4.2 Échiquier et rendu

| Problème | Cause | Correctif |
|---|---|---|
| Deux pièces se superposaient | Un glyphe Unicode **et** une image distante étaient rendus dans le même élément | Suppression du glyphe et de l'image ; un seul SVG `<use>` par pièce |
| Ralentissements et pièces fantômes | Chaque rendu recréait 32 images réseau, et le glisser reconstruisait l'échiquier | Sprite SVG local unique + surlignage en place pendant le glisser |
| Pièces absentes hors ligne | Les SVG venaient de `lichess1.org` | Pièces cburnett embarquées dans `index.html` |
| Badges animés mesurés trop petits dans un onglet caché | Animation non terminée | Mesure après `getAnimations().finish()` (outil de test) |
| Interface plate et peu lisible en profondeur | Cartes et boutons uniformes, contrastes faibles | HUD retravaillé : dégradés, bordures lumineuses, barre d'état par état, échiquier détaché, interrupteurs et curseurs redessinés (v1.6) |
| Échiquier figé visuellement | Une seule palette et coordonnées toujours affichées | 4 thèmes de cases, coordonnées / dernier coup / points légaux activables (v1.7) |

### 4.3 Analyse et coach

| Problème | Cause | Correctif |
|---|---|---|
| Suggestions trop fortes pour un débutant | Un seul niveau de coup conseillé | Curseur Elo + 4 niveaux de précision + options de style |
| Notes qui apparaissaient après coup | Analyse asynchrone | Analyse relancée ~110 ms après chaque position, annulation propre de la recherche précédente |
| Suggestions qui sacrifiaient du matériel | Le meilleur coup n'est pas toujours le plus simple | Pondération par complexité, pièces, échecs et options de style |
| Pas de bilan de partie | Aucune revue globale | Analyse de toute la partie, précision, compteurs, graphique |

### 4.4 Bot et commentaires

| Problème | Cause | Correctif |
|---|---|---|
| Bot silencieux | Aucun système de dialogue | Phrases françaises par qualité de coup, échec et mat, avec anti-répétition |
| Messages qui se chevauchent | Plusieurs zones de notification | Une seule zone `#botSay`, remplacement du texte au lieu d'empiler |
| Commentaire déclenché après un retour arrière | Le texte restait affiché en changeant de position | Masquage du commentaire lors d'un changement de coup |
| Niveau du bot trop fort/faible après plusieurs parties | Niveau fixe | Ajustement par paliers de 3 résultats, ±100 Elo, plafonné |

### 4.5 Données et reprise

| Problème | Cause | Correctif |
|---|---|---|
| Partie perdue à la fermeture | État uniquement en mémoire | Sauvegarde dans `cc.save`, restauration au démarrage |
| Réglages perdus | Aucune persistance | `cc.prefs`, `cc.elo`, `cc.botLevel`, etc. |
| Apprentissage impossible à auditer | Données invisibles | Carte « Mémoire de jeu » avec bilan, détail et bouton « Effacer » |
| Apprentissage faussé par les parties importées | Pas de distinction de source | Les imports et positions FEN sont exclus du profil ; les parties abandonnées sont marquées comme telles |

### 4.6 Partage et diffusion

| Problème | Cause | Correctif |
|---|---|---|
| Impossible d'envoyer l'app facilement | Plusieurs fichiers + dépendances | Dossier autonome + zip avec le dossier à la racine |
| Lien de position perdu après rechargement | Le hash restait dans l'URL | Hash nettoyé après chargement |
| Cache PWA obsolète | Ancienne version conservée | Nom de cache incrémenté à chaque diffusion |

### 4.7 Ouvertures, styles et Elo

| Problème | Cause | Correctif |
|---|---|---|
| Aucun cadre d'ouverture | Toutes les positions étaient jouées « au moteur » | Répertoire choisi pour chaque couleur, lignes SAN validées au chargement |
| Bot qui sortait de la théorie | Aucune mémoire de l'ouverture | Coup de livre joué directement quand les coups joués sont un préfixe de la ligne |
| Style qui provoquait des gaffes | Bonus de style non bornés | Bonus plafonné à la tolérance du niveau ; position saine jamais transformée en position perdante |
| Sacrifices involontaires | Aucun garde-fou | Filtre « éviter les sacrifices », prioritaire sauf s'il ne reste aucune alternative |
| Elo plafonné à 2400 | Curseur et calcul bornés | Curseur 400–3000, paliers cliquables, palier « Grand maître », bot Maître |

### 4.8 Moteur et mat

| Problème | Cause | Correctif |
|---|---|---|
| Impossible de viser un mat en N | Aucune limite de mat | Commande `go mate` de Stockfish, objectif 1 à 10 coups, plafonnée dans le temps |
| Mat annoncé mais ligne fausse ou tronquée | Le score seul ne prouve rien | Rejeu de la ligne avec chess.js ; « vérifié » seulement si la position finale est mat |
| Mat plus long que nécessaire | Le plus court mat dépendait du style | Le plus court mat est toujours prioritaire, pour le coach comme pour le bot |
| Bot fort qui jouait trop vite | Profondeur plafonnée à 14 | Niveau « Maximum » (d24, 9 s) et temps de recherche respecté |
| Aucune mesure de la force | Pas d'indicateur | Test de puissance : profondeur, nœuds/s, comparaison d14 / d40, mat vérifié |

---

## 5. Limites connues

- **Pas de suivi d'une partie chess.com en cours** : ce serait de l'assistance moteur en direct (triche). L'app ne le fait pas et ne le fera pas.
- **Stockfish 10** : moteur volontairement embarqué et stable, pas la dernière version.
- **Apprentissage statistique local** : ce n'est pas un réseau de neurones ni un service distant. Le profil s'appuie sur les notes des coups et les résultats des parties jouées contre le bot. Il faut donc jouer quelques parties pour qu'il devienne pertinent.
- **Données locales au navigateur** : vider les données du site ou changer de navigateur/profil efface la mémoire. Le bouton « Effacer » de la carte permet de repartir de zéro. Les profils v2.0 sont stockés dans le même navigateur : ils ne sont pas synchronisés entre appareils.
- **SmartScreen** : Windows peut encore afficher un avertissement sur un dossier venu d'ailleurs ; la procédure est dans le mode d'emploi.

---

## 6. Fichiers concernés

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète et autonome (v2.1) |
| `Versions.html` | Sélecteur de versions jouables (v0.1 → v2.1) |
| `versions/v0.1.html` … `v2.1.html` | Versions reconstituées ou figées, chacune autonome |
| `Coach-Echecs-Site/` | Site statique prêt à héberger : accueil = choix des versions, `jeu.html` = app |
| `server.ps1` | Serveur statique local (`TcpListener`) |
| `lancer.ps1` | Détection du port, démarrage, ouverture du navigateur |
| `sw.js` / `manifest.webmanifest` | Installation PWA (dossier hors ligne) |
| `VERSIONS.md` | Ce document (livré aussi en `Versions.md`) |
