# Cub3D

> C · MiniLibX · Raycasting

A first-person maze renderer for the 42 curriculum. It turns a grid-based map into a textured scene by casting rays and projecting wall slices.

![Raycasting. Each ray measures the distance to a wall on the map.](docs/project-diagram.svg)

## Explore a map

The checked-in Makefile targets macOS. Install a C compiler, Make, and the macOS version of MiniLibX. Run from the repository root so the relative texture paths resolve.

~~~bash
make
./cub3D parse/map2.cub
~~~

| Input | Action |
| --- | --- |
| `W` / `S` | Move forward or backward |
| `A` / `D` | Strafe left or right |
| `←` / `→` | Rotate the view |
| `Esc` | Quit |

## How a frame is built

- [`parse/`](parse/) reads the `.cub` file, including wall textures, floor and ceiling colors, and the map grid.
- [`execute/castrays.c`](execute/castrays.c) traces rays against the grid.
- [`execute/render.c`](execute/render.c) draws the scene. [`execute/move.c`](execute/move.c) handles movement input and collision checks.
