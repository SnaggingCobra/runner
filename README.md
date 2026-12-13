# Batti

You're Batti, a little robot trying to stay ahead of a few persistent chasers. Pick up batteries, keep moving, and see how long you last.

[Play it in your browser](https://snaggingcobra.github.io/runner/)

## Screenshots

![Batti's simple title screen](menu.png)

![Batti collecting batteries while avoiding a chaser](gameplay.png)

## How to play

- Move with **WASD**, the **arrow keys**, or the on-screen buttons on mobile.
- Press **P** or **Esc** to pause.
- Press **R** to start a new run after a game over.
- Use the **Sound** button to turn audio on or off.

## How I made it

I kept the tech simple: the menu and help screen are HTML and CSS, and the game runs in a JavaScript canvas. There's no framework or game engine. JavaScript handles movement, chasers, collisions, and the score; the browser's audio and local storage APIs take care of sound and your best score.

## What took a few tries

Settling on the menu took longer than I expected. The pixel sprites have dark backgrounds, which looked out of place on the lighter designs I tried, so I kept the menu text-only and left the sprites in the game. Getting the touch controls to feel right on a small screen took some tweaking too.

## Run it locally

Open `index.html` in a browser.
