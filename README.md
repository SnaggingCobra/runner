
# Batti

Batti is a browser based game which involves a player gathering batteries. The player must also evade oncoming enemies. Although initially the game is not very fast, as your score increases so does the speed of the enemies and more of them will start to pursue you.

Play: https://snaggingcobra.github.io/runner/

## Screenshots

### Main Menu
![Main Menu](menu.png)

### Gameplay
![Gameplay](gameplay.png)

## Gameplay

Your goal is to gather batteries, however you must avoid being tagged by enemies. You receive one point per battery and begin with 3 lives.

If tagged, you will Lose a life and return to your initial location. As you continue to collect batteries, the game becomes harder as both the speed of the enemies and their number (an extra is introduced every 15 batteries collected) increases.

Furthermore, there is also a small variation in the way in which each enemy moves, so that they do not all track you in precisely the same manner.

## Controls

| Key | Action |
|---|---|
| W, A, S, D | Move |
| Arrow Keys | Move |
| P or Escape | Pause / Resume |
| R | Restart after game over |

There is also a Sound On/Off button in the top-right corner to toggle the game sounds.

## Running the Game Locally

You can run Batti locally without installing any dependencies or setting up a development environment.

## Development

The game has been produced using HTML, CSS and JavaScript. The HTML and CSS specify the layout and styling and the JavaScript includes the functionality such as player controls, gathering batteries, collision detection, a scoring system and enemy control.

Images representing both the player and enemy as well as sounds and other media are imported from files that are part of the repository. No game engine or extra software is necessary.

## AI Usage

I also used AI in my development. This proved to be especially useful for behaviours such as orbiting and separation. Furthermore, it was of great use for my debugging process and in coming up with ways to solve problems.