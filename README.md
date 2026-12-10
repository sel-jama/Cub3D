# Cub3D

![A first-person corridor with textured walls, a cyan ceiling and a green floor](docs/map2-view.png)

*Illustrated view from the spawn point in [map2.cub](parse/map2.cub), rendered from the map and its four XPM wall textures.*

## From a grid to a corridor

The map stores walls as cells and the player as a compass direction. For each screen column, the raycaster looks for horizontal and vertical grid intersections. The nearest wall determines the height of the column. The wall orientation and hit position determine which strip of texture to draw.

Follow a frame through [ray intersections](execute/castrays.c), [rendering](execute/render.c), and [movement and collisions](execute/move.c).

## Walk this map

On macOS, install MiniLibX, Make, and a C compiler. Start in the repository root so the texture paths resolve.

~~~sh
make
./cub3D parse/map2.cub
~~~

**W / S** move forward and backward · **A / D** strafe · **← / →** turn · **Esc** exits.
