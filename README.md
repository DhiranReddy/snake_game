<h1 align="center">🐍 Snake</h1>

<p align="center">
  <b>The classic Snake game in Python and Pygame: steer the snake, eat the food and grow, without hitting a wall or yourself.</b>
</p>

<p align="center">
  <a href="#run-it"><b>Run it</b></a> ·
  <a href="#controls">Controls</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="Pygame" src="https://img.shields.io/badge/Pygame-2-2E8B57">
  <img alt="College project" src="https://img.shields.io/badge/college_team_project-2022-555">
</p>

<p align="center">
  <img src="docs/gameplay.gif" width="600" alt="Snake gameplay: the snake moves toward the red food and the score rises">
  <br><sub>Real gameplay, recorded from the game itself with a simple bot pressing the arrow keys.</sub>
</p>

---

## What it is

A college team project from 2022 and one of my first Python programs. The whole game is a single file: a game loop that reads the keyboard, moves the snake one block per tick, grows it when it eats, and ends the game when it hits a wall or its own body.

## Run it

```bash
pip install pygame
python code
```

The game opens in a 900 × 600 window.

## Controls

| Key | Action |
| --- | --- |
| Arrow keys or `W` `A` `S` `D` | Change direction |
| `Esc` | Quit |

The snake can't turn straight back on itself.

## How it works

- **Difficulty** is the frame rate: `difficulty = 15` (easy), `30` (medium) or `60` (hard), set at the top of the file.
- **Movement:** each frame the head moves 10 pixels and a new block is added at the front. The tail is removed unless the snake just ate, which is how it grows.
- **Food** appears at a random spot on the grid after each meal, and the score goes up by one.
- **Game over** when the head leaves the window or touches the body. The final score is shown, then the game closes.
