# Batti

Avoid the chasers while collecting batteries. How long can you stay out of reach?

[Play it in your browser](https://snaggingcobra.github.io/runner/)

## Screenshots

![Batti's title screen](menu.png)

![Batti collecting a battery while a chaser closes in](gameplay.png)

## How to play

- Move Batti with **WASD**, the **arrow keys**, or the on-screen controls on a phone or tablet.
- Press **P** or **Esc** to pause.
- After a game over, press **R** to start again.
- Use the sound button to turn audio on or off.

You start with three lives, and each battery adds a point. Getting caught costs a life. The chasers speed up as your score grows, and another joins every 15 batteries. They don't all move the same way, so keep moving.

## How I made Batti

I built Batti with the basics already in the browser. No game engine or extra framework:

- **HTML and CSS** for the menu, help screen, and layout.
- **JavaScript and the Canvas API** for movement, chasers, collisions, and scoring.
- The browser's **audio and local storage** for sound and your best score.

## What took me a while

I tried a few menu designs before settling on this simple one. The pixel art has dark backgrounds that looked odd against the lighter menus, so I left the menu text-only and kept the sprites in the game. I also had to tweak the touch controls to make them work well on smaller screens.

## A note on AI

I used AI for some help with enemy behavior, especially orbiting and spacing, and while debugging.

## Run locally

Open `index.html` in a browser. There's nothing to install or build.
