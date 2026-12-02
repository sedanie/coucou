# MENU-OS : un menu complet, simple et personnalisable pour ta NumWorks

**MENU-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un menu en liste, clair et moderne** : tout est à
portée de main, avec des mini-jeux intégrés, un bloc-notes, une horloge, un
minuteur, des outils, un gestionnaire de fichiers et des paramètres pour
l'habiller à ton goût.

![Aperçu de MENU-OS](docs/apercu.png)

<p align="center"><img src="docs/menu.gif" alt="Navigation dans MENU-OS" width="480"></p>

## Le menu principal

Une seule liste, une barre de titre noire avec l'heure et la batterie, et en
bas un rappel des touches. **1 à 9 et 0** ouvrent directement chaque entrée.

| Touche | Entrée | Ce qu'il y a dedans |
| --- | --- | --- |
| 1 | **Applications** | toutes les applis de la calculatrice (Calculs, Grapheur, Python…) |
| 2 | **Jeux** | tes jeux `.nwa`, avec leur icône |
| 3 | **Mini-jeux** | 5 jeux intégrés, record gardé pour chacun |
| 4 | **Bloc-notes** | des notes enregistrées dans la calculatrice (`note1.txt`…) |
| 5 | **Horloge** | grande horloge numérique + petite horloge à aiguilles, avec la date |
| 6 | **Minuteur** | minuteur et chronomètre (avec tours) |
| 7 | **Outils avancés** | calculatrice, équations, dérivées / intégrales, stats, probas, table périodique, **convertisseur d'unités**, Python |
| 8 | **Fichiers** | dossiers Jeux, Programmes (`.py`), Documents (notes) et Favoris |
| 9 | **Paramètres** | thème clair / sombre, couleur, luminosité, taille du texte, écran de démarrage |
| 0 | **À propos** | version, mémoire libre, batterie |

| | | |
| --- | --- | --- |
| ![Accueil](docs/accueil.png) | ![Applications](docs/applications.png) | ![Mini-jeux](docs/minijeux.png) |
| ![Bloc-notes](docs/blocnote.png) | ![Horloge](docs/horloge.png) | ![Minuteur](docs/minuteur.png) |
| ![Outils](docs/outils.png) | ![Fichiers](docs/fichiers.png) | ![Paramètres](docs/parametres.png) |

## Les mini-jeux

Tous dessinés pour MENU-OS, sans rien installer :

| Jeu | Principe | Touches |
| --- | --- | --- |
| **Serpent** | mange les pommes et grandis sans te mordre | flèches |
| **Raquettes** | renvoie la balle contre la calculatrice, premier à 7 points | ▲ ▼ |
| **Fusion** | fais glisser les tuiles, deux tuiles égales fusionnent | flèches |
| **Mémoire** | regarde la séquence de couleurs puis répète-la | flèches |
| **Blocs** | des pièces de 4 carrés tombent, complète des lignes | ◀ ▶ bouger, ▲ tourner, ▼ descendre, OK poser |

OK rejoue après une partie, Retour revient à la liste. Les records sont
enregistrés dans la calculatrice.

| | | |
| --- | --- | --- |
| ![Serpent](docs/serpent.png) | ![Raquettes](docs/raquettes.png) | ![Fusion](docs/fusion.png) |
| ![Mémoire](docs/memoire.png) | ![Blocs](docs/blocs.png) | ![Fin de partie](docs/fin_partie.png) |

## Les autres pages

- **Bloc-notes** : *Nouvelle note*, puis tape avec **alpha** (minuscules) ou
  **shift + alpha** (majuscules) ; EXE va à la ligne, OK enregistre, Retour
  enregistre et revient. Dans la liste, **effacer deux fois** supprime une
  note.
- **Horloge** : la NumWorks n'a pas d'horloge interne, alors on la règle une
  fois : OK, ◀ ▶ pour choisir heure / minute / jour / mois / année, ▲ ▼ ou
  les chiffres pour changer, OK pour valider. L'heure s'affiche ensuite dans
  la barre de titre. (Elle repart de zéro si la calculatrice est
  réinitialisée.)
- **Minuteur** : ◀ ▶ pour passer de *Minuteur* à *Chrono*. Minuteur : ▲ ▼
  ± 1 minute, + / − ± 10 secondes, OK démarre ou met en pause, effacer remet
  à zéro ; à la fin, la barre de titre clignote. Chrono : OK démarre / pause,
  EXE note un tour, effacer remet à zéro.
- **Convertisseur** (dans Outils avancés) : longueur, masse, température,
  vitesse, temps, aire, volume, données. ▲ ▼ pour la ligne, ◀ ▶ pour choisir,
  les chiffres pour la valeur, EXE inverse les unités.
- **Fichiers** : OK ouvre (un jeu se lance, un script ouvre Python, une note
  s'ouvre dans le bloc-notes) ; **×** ajoute ou retire des favoris ;
  **effacer deux fois** supprime un script ou une note.
- **Paramètres** : ◀ ▶ ou OK pour changer. *Réglages de la calculatrice*
  ouvre les réglages officiels (langue, mode examen, etc.).

| | | |
| --- | --- | --- |
| ![Réglage de l'heure](docs/horloge_reglage.png) | ![Chrono](docs/chrono.png) | ![Convertisseur](docs/convertisseur.png) |
| ![Thème sombre](docs/sombre.png) | ![Sombre, couleur rose](docs/sombre_minijeux.png) | ![Grand texte](docs/grand_texte.png) |
| ![Programmes](docs/programmes.png) | ![À propos](docs/apropos.png) | ![Démarrage](docs/demarrage.png) |

## Touches

| Touche | Action |
| --- | --- |
| ▲ ▼ | monter, descendre dans la liste |
| OK, EXE ou ▶ | ouvrir |
| Retour ou ◀ | revenir en arrière |
| Home | revenir au menu principal |
| 1 à 9, 0 | ouvrir directement une entrée du menu principal |

## Installation

### 1. Obtenir MENU-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. MENU-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/menu-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build MENU-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **MENU-OS-Mac** ou **MENU-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/menu-os.git && cd menu-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer MENU-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8795).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **MENU-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer MENU-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer MENU-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : MENU-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (MENU-OS utilise le port 8795).
- **Données** : les notes sont des fichiers `.txt` et les réglages de MENU-OS un fichier `menuos.cfg`, dans la mémoire de la calculatrice (comme les scripts Python). Une réinitialisation les efface.
- **Horloge** : la NumWorks n'a pas d'horloge interne qui tourne calculatrice éteinte ou après un Reset : il faut régler l'heure une fois après chaque redémarrage.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | le menu en liste, les mini-jeux, le bloc-notes, l'horloge, le minuteur, le convertisseur, les fichiers et les paramètres |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | les tuiles des applis de la calculatrice dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de MENU-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. NumWorks est une marque de NumWorks SAS ; MENU-OS n'est ni affilié ni approuvé par NumWorks.
