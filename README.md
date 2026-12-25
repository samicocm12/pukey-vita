# PUKEY GODDESS SHOT TRICK – PS Vita

*[Version française](README.fr.md)*

![Pukey after a drink](docs/images/round.jpg)

An unofficial PS Vita port of **[PUKEY GODDESS SHOT TRICK](https://store.steampowered.com/app/4150720/)** by **Alliance Arts** and **WHO YOU** (*Drunken Goddess Reflux* on the English Steam page). The program is new, written for the console: it runs the game's own scripts and draws the game with [vitaGL](https://github.com/Rinnegatamante/vitaGL).

| | |
|---|---|
| ![Choosing the drinks](docs/images/drinks.jpg) | ![Playing a card](docs/images/card.jpg) |
| ![The bar between two rounds](docs/images/bar.jpg) | ![Searching the bar](docs/images/search.jpg) |
| ![After a few strong drinks](docs/images/drunk.jpg) | ![The controls menu](docs/images/controls.jpg) |

*Pictures taken on a real Vita, some with a slightly older version whose lighting was different. The counter at the top left is not part of the game.*

*The game shows characters drinking a lot of alcohol, getting very drunk and vomiting.*

## What it offers

- The whole game: the four levels, the searches of the bar, cards, souls, the eleven endings and the Challenge mode.
- **Touch screen and buttons.**
- A menu added to the options to choose what each button does.
- Frame limit of **30, 45 or 60 fps**, set separately for the rounds and the searches.
- Larger text if you want it: 100, 125 or 150 %.
- Texts in the game's 15 languages. Voices are in Japanese, as on PC.

## Installation

### 1. Prepare the console

You need a modified Vita (HENkaku / Ensō, see [vita.hacks.guide](https://vita.hacks.guide)), with about **1.5 GB free** on the memory card.
You need libshacccg.suprx
(https://github.com/Rinnegatamante/ShaRKBR33D/releases)

### 2. Get the game

1. Download DATA folder here and put at ux0:data :
https://mega.nz/file/PKpi1JQY#TUZZIFio1LyDvM1Q_GzicFJh-oupp0Uqfp1t5SL-8t4

3. Download and copy `PukeyVita.vpk` (from the **Releases** page) to the console and install it with VitaShell.

4. Start the game. **The first start is longer**, because the console prepares the graphics: the screen can stay black for several minutes, do not turn it off. The game does not use the Internet.

## Controls

| Button | In a round | Searching the bar |
|---|---|---|
| Arrows | choose | – |
| ✕ | confirm | examine |
| ○ | back | – |
| □ | refuse, when the game asks a question | – |
| Left stick | – | walk |
| Right stick | – | look around |
| START | menu | menu |

These are the default buttons. You can change them in the game's options.

## Known limits

- Lighting, fog and some effects were rewritten for the Vita: the picture is close to the PC version, not identical.
- The frame rate can drop below the chosen limit in the heaviest scenes.
- Not checked: PS TV, and long standby.

## Troubleshooting

| What you see | What to check |
|---|---|
| "Some of the game's files are missing" | the copy was incomplete: copy the `PukeyVita` folder again |
| "libshacccg.suprx is missing" | the file is in `ur0:data/` (step 1) |

The game writes what it does to `ux0:data/PukeyVita/log.txt`: join this file when you report a problem.

**Save files:** `GameData.sav` and `ChallengeData.sav`, in `ux0:data/PukeyVita/`. Copy them before an update.

## Credits

- **Alliance Arts** (publisher and developer) and **WHO YOU** (developer), for the game, and for allowing this port.
- **Rinnegatamante**, for [vitaGL](https://github.com/Rinnegatamante/vitaGL), vitaShaRK and ShaRKBR33D.
- The **[VitaSDK](https://vitasdk.org)** team and the authors of its libraries.
- **The FreeType Project**, for [FreeType](https://freetype.org).
- **Tokyoship**, for the [drawing of the Vita](https://commons.wikimedia.org/wiki/File:PlayStation_Vita_illustration.svg) in the buttons menu, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), resized.

## Rights

PUKEY GODDESS SHOT TRICK, its name, characters and pictures belong to Alliance Arts Inc. and their owners. This port is a fan project: it is free, brings in no money, and is not linked to Sony or Epic Games. **If you like the game, buy it.**
