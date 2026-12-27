# Shape Surge

A bullet heaven in plain circles, triangles and squares. You steer, your weapons fire by themselves, the swarm keeps growing.

**[Play it in your browser](https://phoenix-valentine.github.io/bulletheaven/)** (phone or computer, no install)

![Shape Surge gameplay](media/shape-surge.gif)

## Controls

| | Phone | Computer |
|---|---|---|
| Move | Drag anywhere | WASD or arrow keys |
| Choose an upgrade | Tap a card | Click, or 1 / 2 / 3 |
| Pause | Settings panel | P |
| Mute | Sound volume slider | M |
| Live settings | Gear button | T |

## What's in it

- 4 weapons with 5 levels each, 7 passive upgrades, 4 enemy types plus elites
- Level-up choices that change how you play, a difficulty ramp and an instant restart
- 23 live settings for speed, damage, spawn rate, sound, screen shake and more, applied while the game runs
- Sound effects for every shot, hit, kill and pickup, synthesised in code

| Level up | Live settings | Phone |
|---|---|---|
| ![Level-up cards](media/screenshot-2-level-up.png) | ![Settings panel](media/screenshot-4-settings.png) | <img src="media/screenshot-5-phone.png" width="150" alt="Phone view"> |

## How it's built

- One HTML file of about 120 KB: plain JavaScript and canvas, with no libraries, engine, image or audio files
- Pooled objects and a spatial grid keep hundreds of enemies cheap to simulate
- Swept collision, so fast shots never pass through an enemy at any frame rate
- Render resolution adapts when a device can't keep up

## How it was tuned

Simulated players of three skill levels played thousands of runs, and the results shaped the difficulty curve. In the final set (30 runs per level, random upgrades), median survival was 6:42 for careless play, 7:36 for average and 8:52 for sharp. Layout and touch input were tested in emulated phone browsers.

Designed and directed by the repository owner, with code written using an AI coding assistant (Claude).

## Run it locally

Download `index.html` and open it. That's the whole game.

`incremental.html` is a separate experiment that turns the same game into an incremental one.
