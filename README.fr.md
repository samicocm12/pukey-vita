# PUKEY GODDESS SHOT TRICK – PS Vita

*[English version](README.md)*

![Pukey après un verre](docs/images/round.jpg)

Un portage non officiel sur PS Vita de **[PUKEY GODDESS SHOT TRICK](https://store.steampowered.com/app/4150720/)**, d'**Alliance Arts** et **WHO YOU** (*Drunken Goddess Reflux* sur la page Steam anglaise). Le programme est nouveau, écrit pour la console : il exécute les scripts du jeu et l'affiche avec [vitaGL](https://github.com/Rinnegatamante/vitaGL).

**Gratuit, et sans les données du jeu : il faut ta propre copie du jeu sur Steam.**

> **Pas encore jouable par d'autres personnes.** L'outil qui prépare les fichiers à partir de ta copie n'est pas prêt (étape 3). Sans ces fichiers, le VPK seul ne fait pas tourner le jeu.

| | |
|---|---|
| ![Le choix des boissons](docs/images/drinks.jpg) | ![Une carte jouée](docs/images/card.jpg) |
| ![Le bar entre deux manches](docs/images/bar.jpg) | ![La fouille du bar](docs/images/search.jpg) |
| ![Après quelques verres bien forts](docs/images/drunk.jpg) | ![Le menu des commandes](docs/images/controls.jpg) |

*Images prises sur une vraie Vita, certaines avec une version un peu plus ancienne dont l'éclairage était différent. Le compteur en haut à gauche ne fait pas partie du jeu.*

*Le jeu montre des personnages qui boivent beaucoup d'alcool, sont très ivres et vomissent.*

## Ce qu'il propose

- Tout le jeu : les quatre niveaux, les fouilles du bar, les cartes, les âmes, les onze fins et le mode Défi.
- **Écran tactile et boutons.**
- Un menu ajouté aux options pour choisir l'action de chaque bouton.
- Limite de **30, 45 ou 60 images par seconde**, réglée à part pour les manches et les fouilles.
- Texte plus grand si tu veux : 100, 125 ou 150 %.
- Textes dans les 15 langues du jeu. Les voix sont en japonais, comme sur PC.

## Installation

### 1. Préparer la console

Il faut une Vita modifiée (HENkaku / Ensō, voir [vita.hacks.guide](https://vita.hacks.guide)), avec environ **1,5 Go libres** sur la carte mémoire.

Installe et lance [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D/releases) : il extrait `libshacccg.suprx` de ta console. Le fichier doit se trouver dans `ur0:data/`.

### 2. Avoir le jeu

Achète et installe [le jeu sur Steam](https://store.steampowered.com/app/4150720/). Le portage a été fait avec la version **1.0.2** (build Steam 27430232).

### 3. Préparer les fichiers pour la Vita

**Cet outil n'est pas encore disponible.** Il lira ta copie Steam et créera un dossier `PukeyVita`, sans modifier ton jeu.

Merci de ne pas demander les fichiers préparés, et de ne pas les partager : c'est le jeu lui-même.

### 4. Copier sur la Vita

1. Avec VitaShell (USB ou FTP), copie le dossier `PukeyVita` dans `ux0:data/`. Tu dois avoir `ux0:data/PukeyVita/bar`, `ux0:data/PukeyVita/ui`, etc.
2. Copie `PukeyVita.vpk` (page **Releases**) sur la console et installe-le avec VitaShell.
3. Lance le jeu. **Le premier démarrage est plus long**, car la console prépare les graphismes : l'écran peut rester noir plusieurs minutes, ne l'éteins pas. Le jeu n'utilise pas Internet.

## Commandes

| Bouton | En manche | Pendant une fouille |
|---|---|---|
| Flèches | choisir | – |
| ✕ | valider | examiner |
| ○ | retour | – |
| □ | refuser, quand le jeu pose une question | – |
| Stick gauche | – | marcher |
| Stick droit | – | regarder autour |
| START | menu | menu |

Ce sont les boutons de départ. Tu peux les changer dans les options du jeu.

## Limites connues

- L'éclairage, la brume et certains effets ont été réécrits pour la Vita : l'image est proche de la version PC, pas identique.
- La fluidité peut passer sous la limite choisie dans les scènes les plus lourdes.
- Pas vérifié : la PS TV et la veille prolongée.

## En cas de problème

| Ce que tu vois | À vérifier |
|---|---|
| « Il manque des fichiers du jeu » | la copie était incomplète : recopie le dossier `PukeyVita` |
| « Il manque libshacccg.suprx » | le fichier est dans `ur0:data/` (étape 1) |

Le jeu écrit ce qu'il fait dans `ux0:data/PukeyVita/log.txt` : joins ce fichier quand tu signales un problème.

**Sauvegardes :** `GameData.sav` et `ChallengeData.sav`, dans `ux0:data/PukeyVita/`. Copie-les avant une mise à jour.

## Remerciements

- **Alliance Arts** (éditeur et développeur) et **WHO YOU** (développeur), pour le jeu, et pour avoir autorisé ce portage.
- **Rinnegatamante**, pour [vitaGL](https://github.com/Rinnegatamante/vitaGL), vitaShaRK et ShaRKBR33D.
- L'équipe de **[VitaSDK](https://vitasdk.org)** et les auteurs de ses bibliothèques.
- **The FreeType Project**, pour [FreeType](https://freetype.org).
- **Tokyoship**, pour le [dessin de la Vita](https://commons.wikimedia.org/wiki/File:PlayStation_Vita_illustration.svg) du menu des boutons, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), redimensionné.

## Droits

PUKEY GODDESS SHOT TRICK, son nom, ses personnages et ses images appartiennent à Alliance Arts Inc. et à leurs propriétaires. Ce portage est un projet de fan : il est gratuit, ne rapporte rien, et n'est lié ni à Sony ni à Epic Games. **Si le jeu te plaît, achète-le.**
