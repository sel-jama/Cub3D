# Cub3D

[From a grid to a corridor](#from-a-grid-to-a-corridor) · [Walk this map](#walk-this-map) · [Rendering pipeline](#rendering-pipeline) · [Map contract and implemented behavior](#map-contract-and-implemented-behavior) · [Source and build details](#source-and-build-details)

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

## Rendering pipeline

~~~mermaid
flowchart TD
    M["Map and texture configuration"] --> P["Player position and heading"]
    P --> H["Horizontal grid intersections"]
    P --> V["Vertical grid intersections"]
    H --> D["Nearest wall and corrected distance"]
    V --> D
    D --> T["Texture coordinate and wall height"]
    T --> I["Image buffer"]
~~~

The implementation checks horizontal and vertical grid crossings separately for each ray. It retains the closest hit and its wall orientation. The renderer corrects distance relative to the viewing direction, projects a wall strip, and samples the appropriate XPM texture. Keeping ray information separate from texture sampling makes the transition from map geometry to pixels explicit.

## Map contract and implemented behavior

A `.cub` configuration provides `NO`, `SO`, `WE`, and `EA` wall textures plus floor and ceiling RGB values. The grid uses `1` for walls, `0` for floor, and a compass marker for the player’s initial orientation. Parsing validates configuration and map contents before the graphical loop begins.

The game state holds the window, image data, loaded textures, player position, and per-ray measurements. Key presses set walk, strafe, and rotation directions. Movement checks prospective coordinates against map boundaries and wall cells. Releasing a key resets its direction. [State structures](execute/cub3d.h) · [Input and collision handling](execute/move.c)

## Source and build details

| Component | Source |
| --- | --- |
| Configuration parsing and map checks | [parse/](parse/) |
| Intersection calculations | [castrays.c](execute/castrays.c), [cast_utils.c](execute/cast_utils.c) |
| Projection and texture rendering | [render.c](execute/render.c), [render_2.c](execute/render_2.c) |
| Texture loading and initialization | [load_needs.c](execute/load_needs.c), [init.c](execute/init.c) |

The Makefile links MiniLibX with macOS OpenGL and AppKit frameworks and builds the bundled Libft. Ensure `mlx.h` and `libmlx` are in compiler search paths. A Linux MiniLibX installation requires platform-specific linker changes, so the supplied command targets macOS. Sample maps must be launched from the root because their texture paths are relative.

### Engineering focus

The geometric challenge is keeping collision coordinates, ray distances, and texture coordinates in the same map space. Selecting between horizontal and vertical hits determines both visibility and the texture face. Distance correction keeps walls visually straight as the ray angle changes.
