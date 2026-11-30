# Batti

Batti is a small survival game that runs in your browser. Pick up batteries to build your score, keep moving when enemies close in, and see how long you can stay alive. It starts quietly, but collecting batteries makes the chase harder.

## Play

Play the game in your browser: [snaggingcobra.github.io/runner](https://snaggingcobra.github.io/runner/).

To run it locally, download or clone this project and open `index.html` in a browser. There’s no build step or package install.

## Controls

| Key | Action |
| --- | --- |
| **WASD** or **Arrow keys** | Move |
| **P** or **Escape** | Pause or resume |
| **R** | Restart after game over |

Use the **Sound On/Off** button in the top-right corner to mute or unmute the audio.

## How a run works

Each battery is worth one point. You start with three lives; when an enemy catches you, you lose a life and return to your starting spot. Enemies get faster as your score grows, and another one joins the chase every 15 batteries. The different enemy types move a little differently, so they don’t all follow the same path.

## Screenshots

![Batti's main menu](screenshot-menu.png)

![A moment from a Batti run](screenshot-gameplay.png)

## How it’s made

Batti is built with plain HTML, CSS, and JavaScript. The game itself is drawn on an HTML canvas; the character and enemy artwork, effects, and audio are loaded from the image and sound files in this repository. There’s no game engine or external runtime dependency.

## AI use

I used AI as a coding assistant while working on enemy movement, including the orbiting and spacing behavior, and when investigating bugs and implementation questions. I made the decisions about what to keep and how the game should play.
