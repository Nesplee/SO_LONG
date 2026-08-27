<div align="center">
  <img src=".assets/banner.png" width="100%" alt="so_long banner" />

  <p>
    <b>A small 2D sprite-based game built with miniLibX: collect every item, dodge the enemies, and reach the exit in as few moves as possible.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
    <img src="https://img.shields.io/badge/Norminette-passing-2ea44f?style=for-the-badge" alt="Norm passing" />
    <img src="https://img.shields.io/badge/grade-125%2F100-5ec8c5?style=for-the-badge" alt="Grade 125/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Project%20Structure-2b3137?style=flat-square" alt="Project Structure" />
    <img src="https://img.shields.io/badge/-Function%20Reference-2b3137?style=flat-square" alt="Function Reference" />
    <img src="https://img.shields.io/badge/-Game%20in%20Action-2b3137?style=flat-square" alt="Game in Action" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

`so_long` loads a `.ber` map file, draws it tile by tile with miniLibX, and lets the player
move around with `WASD` to collect every item on the map before reaching the exit. The map
itself defines the whole level: walls, floor, the player's start, every collectible, and the
exit, and it's rejected outright if it isn't rectangular, isn't fully walled in, or doesn't
have a valid path from the player to every collectible and the exit.

Beyond the mandatory static rendering, this implementation adds animated player and
collectible sprites, moving enemies, and a live HUD showing the move and collectible count.

**[Read the full subject](.assets/SO_LONG.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

Mandatory static renderer plus a substantial bonus scope: animation, enemies, and a HUD.

- **The map is validated before a single pixel is drawn.** Rectangularity, a complete wall border, exactly one player start, and a reachable path to every collectible and the exit are all checked up front; an invalid map never reaches the rendering stage.
- **Path validity is checked with an actual reachability search, not a guess.** `check_valid_path` walks the map from the player's position to confirm every collectible and the exit can actually be reached, not just that they exist somewhere on the grid.
- **The bonus adds directional, animated sprites.** The player has separate frame sets for facing left and right (`player_sprites`, `player_left_sprites`), cycled on a timer (`FRAME_DELAY`) rather than showing a single static image while moving.
- **Enemies patrol the map independently of the player.** Enemy tiles (`N`) get their own animated sprite set and movement logic, adding a second thing to react to besides collectibles.
- **A live HUD tracks moves and collectibles in real time.** `render_hud` redraws the move counter and remaining-collectible count every frame, directly on top of the game view.
- **Every image and map allocation is freed on every exit path.** Whether the game ends by reaching the exit, closing the window, or hitting a fatal map error, `cleanup_game` and `free_images` run before the process exits.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

```bash
make        # builds so_long (mandatory: static rendering)
make bonus  # builds so_long_bonus (animations, enemies, HUD)
make clean  # removes object files
make fclean # removes object files and both binaries
make re     # fclean + all
```

```bash
./so_long maps/test.ber
./so_long_bonus maps/test3_bonus.ber
```

A `.ber` map is a rectangular grid of characters: `1` for walls, `0` for floor, `C` for a
collectible, `E` for the exit, `P` for the player's start, and (bonus only) `N` for an enemy.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

Most of the actual engineering in `so_long` is in rejecting a bad map before rendering,
not in the rendering itself.

> [!NOTE]
> **A map is rejected for being unrectangular before anything else is checked.** Every row has to be the same length; a ragged map fails immediately rather than producing an out-of-bounds read later during rendering or path checking.

> [!IMPORTANT]
> **The map must be fully enclosed by walls, with exactly one player start.** Both are checked structurally against the raw grid, before any pathfinding runs, since a map with zero or multiple `P` tiles has no well-defined starting position to search from.

> [!TIP]
> **Path reachability is checked once, not re-verified on every move.** `check_valid_path` runs a single flood-fill-style search at load time to confirm every collectible and the exit are reachable; the game doesn't need to re-check this while the player is moving, since the map itself never changes.

> [!WARNING]
> **Animated sprites and the game loop both run off the same MLX hook.** `animation_loop` advances sprite frames on a timer inside the same loop that redraws the scene; getting `FRAME_DELAY` wrong shows up immediately as sprites that animate too fast, too slow, or not at all.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="project-structure"></a>
<h2 align="center">Project Structure</h2>

```text
SO_LONG/
├── so_long.h              # Mandatory: t_game struct and prototypes
├── main.c                 # Entry point: load map, init window, run loop
├── map_read.c             # Reads the .ber file into an in-memory grid
├── map_check.c            # Structural map validation
├── map_check2.c           # Character and component validation
├── map_path.c             # Reachability check to collectibles and exit
├── map_render.c           # Tile-by-tile drawing of the static scene
├── game_moves.c           # WASD movement and collision handling
├── window_handle.c        # MLX window setup and close handling
├── utils.c                # Cleanup and error handling
├── bonus/
│   ├── so_long_bonus.h    # Adds enemies, animation, and HUD state
│   ├── main_bonus.c       # Bonus entry point
│   ├── game_hooks_bonus.c # Key hooks and the animation loop
│   ├── game_moves_bonus.c # Movement with direction-aware sprites
│   ├── map_load_bonus.c   # Loads every sprite set (player, enemy, collectible)
│   ├── map_render_bonus.c / map_render2_bonus.c  # Scene and HUD rendering
│   └── map_check_bonus.c / map_check2_bonus.c / map_path_bonus.c / map_read_bonus.c
├── assets/                # .xpm sprite sheets for player, enemies, collectibles
├── maps/                  # Example .ber map files
├── Libft/                 # Personal libft, vendored for this project
├── Makefile               # all / bonus / clean / fclean / re
└── .assets/               # Subject PDF, banner, sprite previews, grade screenshot
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="function-reference"></a>
<h2 align="center">Function Reference</h2>

<table width="100%">
<tr><th width="26%">Function</th><th>Purpose<img src=".assets/spacer.png" width="900" height="1" alt="" /></th></tr>
<tr><td colspan="2" align="right"><img src=".assets/badges/map.png" height="22" alt="Map Loading & Checking" /></td></tr>
<tr><td align="center"><a href="map_read.c"><code>read_map</code></a></td><td>Reads the <code>.ber</code> file into an array of strings</td></tr>
<tr><td align="center"><a href="map_check.c"><code>check_map</code></a></td><td>Runs every structural validation on the loaded map</td></tr>
<tr><td align="center"><a href="map_check2.c"><code>check_components</code></a> / <a href="map_check2.c"><code>check_valid_chars</code></a></td><td>Verify the map has exactly the required elements and only valid characters</td></tr>
<tr><td align="center"><a href="map_path.c"><code>check_valid_path</code></a></td><td>Confirms every collectible and the exit are reachable from the player's start</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/rendering.png" height="22" alt="Rendering" /></td></tr>
<tr><td align="center"><a href="map_render.c"><code>render_map</code></a></td><td>Draws the full static scene, tile by tile</td></tr>
<tr><td align="center"><a href="so_long.h"><code>load_images</code></a></td><td>Loads every sprite used by the mandatory renderer</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/gameloop.png" height="22" alt="Game Loop & Input" /></td></tr>
<tr><td align="center"><a href="game_moves.c"><code>handle_movement</code></a></td><td>Moves the player and updates the move counter</td></tr>
<tr><td align="center"><a href="window_handle.c"><code>init_window</code></a> / <a href="window_handle.c"><code>close_window</code></a></td><td>Open the MLX window and handle a clean exit</td></tr>
<tr><td align="center"><a href="utils.c"><code>cleanup_game</code></a></td><td>Frees every allocation before the program exits</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/bonus.png" height="22" alt="Bonus: Animation & Enemies" /></td></tr>
<tr><td align="center"><a href="bonus/game_hooks_bonus.c"><code>animation_loop</code></a></td><td>Advances every sprite's animation frame on a timer</td></tr>
<tr><td align="center"><a href="bonus/game_hooks_bonus.c"><code>key_hook</code></a> / <a href="bonus/game_hooks_bonus.c"><code>set_direction</code></a></td><td>Handle key input and update the player's facing direction</td></tr>
<tr><td align="center"><a href="bonus/map_load_bonus.c"><code>load_player_sprites</code></a> / <a href="bonus/map_load_bonus.c"><code>load_enemy_sprites</code></a></td><td>Load every directional and animation frame for players and enemies</td></tr>
<tr><td align="center"><a href="bonus/map_render2_bonus.c"><code>render_enemies</code></a></td><td>Draws every enemy at its current animation frame</td></tr>
<tr><td align="center"><a href="bonus/map_render2_bonus.c"><code>render_hud</code></a></td><td>Draws the live move counter and remaining collectibles</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="game-in-action"></a>
<h2 align="center">Game in Action</h2>

<div align="center">

| Player | Player (reversed) | Collectible | Enemy |
|:---:|:---:|:---:|:---:|
| <img src=".assets/player_animation.gif" width="96px"/> | <img src=".assets/player_reverse_animation.gif" width="96px"/> | <img src=".assets/collectible_animation.gif" width="96px"/> | <img src=".assets/enemy_animation.gif" width="96px"/> |

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>2D rendering and event handling with miniLibX</td><td align="center">Graphics</td></tr>
<tr><td>Map validation and reachability checking</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Sprite animation driven by a timed game loop</td><td align="center">Graphics</td></tr>
<tr><td>Resource cleanup across every possible exit path</td><td align="center">Rigor</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/125.png" alt="so_long grade" width="220px" />
  <br/>
  <sup><i>Validated on January 27, 2025, ~70 hours</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
