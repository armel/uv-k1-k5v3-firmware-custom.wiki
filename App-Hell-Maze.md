> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Hell-Maze/).

# Hell Maze

This page documents the `Hell Maze` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`Hell Maze` is a first-person maze shooter rendered on the radio's `128 × 64` monochrome display. Its fixed-point raycaster draws distance-dithered brick, stone, and pillar walls, a dotted floor, scaled enemies hidden correctly behind walls, and the player's weapon.

![Hell Maze game](images/hellmaze.png)

Seven demons move through the maze. A demon that sees the player approaches and attacks at close range for ten health points every half second. Two hits defeat an enemy. Eliminate all seven to clear the maze; reaching zero health ends the game.

| Key | Action |
| --- | --- |
| `2` / `8` | Move forward / backward |
| `4` / `6` | Turn left / right |
| `1` / `3` | Strafe left / right |
| `PTT` or `5` | Fire; PTT can be held while pressing a movement key |
| `M` | Open the help page and pause; press again to resume |
| `5` after win/game over | Start a new game |
| `EXIT` | Exit the application |

The status bar shows health (`H`), ammunition (`A`), and kills (`K`). Shot, empty-click, enemy, attack, and end-of-game sounds are generated on the radio speaker. Progress is not retained after exit.

Hell Maze uses original graphics and a fixed-point raycasting implementation; it does not contain id Software code or assets.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [Recent changes](./Recent-changes)
