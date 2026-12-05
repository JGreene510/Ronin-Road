# Ronin Road

**A pixel-art samurai beat-'em-up that runs right in your browser.**
One HTML file. No downloads, no installs, no dependencies.

### ▶ [Play it here](https://jgreene510.github.io/ronin-road/)

![Main menu](screenshots/menu.png)

## The story

The shrine bell of Mizuhara village has been silent for forty days. Warlord Kurogane's men stole it to melt down for iron. Sora, a ronin with no lord and one good sword, was only passing through. Nobody asked him to help. He went anyway.

Fight your way down five stretches of road, bow to the villagers you meet, rest at the shrines, and decide how you want to be remembered.

![Orchard Road](screenshots/orchard-road.png)
![Burned Mill](screenshots/burned-mill.png)

## Features

- **Scrolling beat-'em-up action** with depth: walk up and down the road, not just left and right.
- **Five distinct stages**, each with its own look, music and hazard: Orchard Road (rolling barrels), Misty Bridge (pits), Burned Mill (fire), Lantern Stairs (falling lanterns) and Kurogane's Courtyard (lightning).
- **Seven enemy types**: bandits, archers, spearmen, shadow ninjas, ronin guards, a rival duelist and a warlord. Enemies can fall into pits too.
- **Honor system:** bow to villagers to earn honor, strike one and you lose it. Your honor decides which duels you are offered, how much the shrine heals, and how the story ends.
- **Two duels:** earn enough honor and the rival Hayate and the warlord Kurogane will face you one-on-one instead of ambushing you.
- **Sword, block, parry, combo finisher and throwing stars.** Time a block just before a hit to parry.
- **Three lives**, with an extra life every 1000 points.
- **Shrine rest stops** between stages, where you choose a blessing.
- **Training stage**, three difficulty levels, and a cinematic ending with a results card and rank.
- **Fully remappable controls** for keyboard and gamepad (Options menu). Settings are saved in your browser.
- **Everything is generated in code:** the graphics are drawn on a canvas and the music and sound effects are synthesized live. There are no image or audio files.

![Shrine](screenshots/shrine.png)

## Controls

| Action | Keyboard | Xbox / standard gamepad |
|---|---|---|
| Move | Arrow keys or WASD (up/down walk into the road) | Left stick or D-pad |
| Jump | Space | A |
| Slash | J or Z | X or RT |
| Block / parry | K or X | B, LB or LT |
| Bow to villagers | C | Y |
| Throw a star | V or L | RB |
| Full screen | F (or double-click) | |
| Mute | M | |
| Back to menu | Esc | Back |

Everything can be changed in **Options** on the main menu. On a controller, press any button once so the browser notices it. On touch screens, on-screen buttons appear.

## Run it yourself

No setup needed. Download this repository and **double-click `index.html`**. It runs in any modern browser (Chrome, Edge, Firefox, Safari).

If you prefer a local web server:

```
python3 -m http.server 8000
```

then open <http://localhost:8000>.

## Project layout

```
index.html        the whole game (HTML + CSS + JavaScript)
about.html        a styled About page
ABOUT.md          the same About text for GitHub
LICENSE           MIT license
screenshots/      images used in this README
```

## Credits and dedication

*Dedicated to my brother, Michael. This was inspired by you, and all the time we spent as kids playing Final Fight, and the Usagi Yojimbo game.*

Programmed by AI, Directed by John Greene.

Read more in [ABOUT.md](ABOUT.md).

## License

Released under the [MIT License](LICENSE). The code, characters, artwork and music in this project are original.

## Disclaimer

Ronin Road is an original work. It is not affiliated with, endorsed by, or connected to Capcom (Final Fight), Stan Sakai (Usagi Yojimbo), or their publishers. Those names appear only in the dedication, to describe where the inspiration came from. All trademarks belong to their respective owners.
