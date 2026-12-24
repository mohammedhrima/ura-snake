# ura snake

<p align="center">
  <img src="assets/demo.gif" width="640" alt="snake eating apples">
</p>

Grid snake written in Ura. The board is 32 by 22 cells. Four apples stay on the field. Eating one grows the snake, raises the score and speeds the snake up a little.

The run waits on a title card until you press an arrow, WASD or Space. Arrows or WASD steer, and quick turns are queued, so up then left inside one step keeps both. Space pauses. R starts a new run. Escape quits. Hitting a wall or the body ends the run. Filling the whole board wins it.

The best score is kept in `~/.ura-snake`, so it survives a restart. The window draws every frame and the snake slides between cells.

Open [`assets/demo.mp4`](assets/demo.mp4) for the same clip at a smoother frame rate.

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

## Built with

| Tool | Used for |
|---|---|
| [Ura](https://github.com/uranest/ura) | the compiler |
| [core](https://github.com/uranest/core) | Ura standard library: Array, String, File, env, time, io |
| [graphics](https://github.com/uranest/graphics) | window, color and events over SDL2 |
| [cstd](https://github.com/uranest/cstd) | C standard library bindings |
| [test](https://github.com/uranest/test) | checks for the test suite |
| [SDL2](https://github.com/libsdl-org/SDL) | the window, keys and pixels under graphics |

More about Ura: [uranest.github.io/website](https://uranest.github.io/website)
