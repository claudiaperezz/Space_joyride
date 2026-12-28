# Space Joyride

![An astronaut dodging lasers and missiles, with a drone behind](docs/cover.png)

A side-scrolling game made with Unity. You are an astronaut who never stops moving forward, chased by a drone and surrounded by lasers, while everything gets faster and faster.

![Unity](https://img.shields.io/badge/Unity-6000.2-black?logo=unity) ![C#](https://img.shields.io/badge/C%23-21%20scripts-512BD4)

![A real run in which the astronaut catches a planet and gets a power-up](docs/gameplay.gif)

## How to play

Hold the left mouse button or the space bar to climb, and let go to fall. That is the only control. Stars add to your score, and every 15 stars a planet appears. Catch it to get one of five power-ups at random, which lasts 15 seconds.

| Power-up | What changes |
|---|---|
| Slow | Lasers, stars and planets move at 60% of their speed |
| Mini | The astronaut shrinks and fits through smaller gaps |
| Inverted controls | Holding the button makes you fall |
| Gravity flip | You are always on the ceiling or on the floor, never in between |
| Toggle | Each press jumps from the ceiling to the floor or back |

## What you have to avoid

- **Lasers** appear at random heights and angles. As the speed grows, they also come more often.
- **The drone** stays behind you, copies your height and fires a missile every two seconds.

One touch ends the run.

## How it is built

```mermaid
flowchart LR
    Star --> GameManager
    GameManager --> ItemSpawner --> PowerBox --> PowerUpManager --> PlayerController
    DroneAI --> Missile --> PlayerController
    PlayerController --> GameManager
    PowerUpManager --> UIEvents --> UIPowerUpMessage
```

- **One place for the state of the run.** `GameManager` holds the score, the stars, the speed of the world and the end of the game. Lasers, stars and planets read the speed from it, so slowing the world down takes a single call.
- **One power-up at a time.** The first version allowed several at once, and testing showed that it was hard to follow. Activating one now clears the previous one.
- **Messages through events.** When a power-up starts, `PowerUpManager` announces it and the interface shows its name, without either knowing about the other.
- **A simpler drone.** We considered a more complex enemy, even one with machine learning. A drone that follows the player played just as well, so we kept the simple one.

The code is in [`Assets/Scripts`](Assets/Scripts).

## Open the project

1. Install [Unity Hub](https://unity.com/download) and Unity 6000.2.6f2.
2. Clone this repository and add the folder in Unity Hub.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.

## Documents

Written during the course, in Spanish: [user stories](docs/user_stories.pdf), [first class diagram](docs/uml_initial.pdf), [final class diagram](docs/uml_final.pdf) and [final report](docs/final_report.pdf).

## About

Project by a team of two, in the degree in Mathematical Engineering and Artificial Intelligence at Comillas ICAI.

The astronaut comes from the pack *Comic Battle Royale*, the drone from *Tiny Ships* and the background from *Dynamic Space Background*. They belong to their authors.
