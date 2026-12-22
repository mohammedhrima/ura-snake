# ura snake

<p align="center">
  <img src="assets/demo.gif" width="640" alt="snake eating apples">
</p>

Grid snake written in Ura. The board is 32 by 22 cells. Four apples stay on the field. Eating one grows the snake and raises the score.

Arrows or WASD steer. Space pauses. R starts a new run. Escape quits. Hitting a wall or the body ends the run.

The window draws every frame. The snake slides between cells so the motion stays smooth.

## Run

```
ura install
ura main.ura -O3
./main
```

Needs `libsdl2`.

Open `assets/demo.mp4` for the full clip.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
