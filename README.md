# ura snake

<p align="center">
  <img src="assets/demo.gif" width="640" alt="snake eating apples">
</p>

Grid snake written in Ura. The board is 32 by 22 cells. Four apples stay on the field. Eating one grows the snake, raises the score and speeds the snake up a little.

The run waits on a title card until the first key. Arrows or WASD steer, and quick turns are queued, so up then left inside one step keeps both. Space pauses. R starts a new run. Escape quits. Hitting a wall or the body ends the run. Filling the whole board wins it.

The best score is kept in `~/.ura-snake`, so it survives a restart. The window draws every frame and the snake slides between cells.

## Run

```
ura install
ura main.ura -O3
./main
```

Needs `libsdl2`.

## Tests

```
ura tests
./check
```

The checks cover the turn queue, apples, the wall, a nearly full board, the win, and the saved best score.

Open `assets/demo.mp4` for the full clip.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
