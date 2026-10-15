> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Snake/).

# Snake

This page documents the `Snake` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Snake` is a classic Nokia-style game played on a `31 × 13` grid. Eat the food to grow the snake and score `10` points. Hitting the border or the snake's own body ends the game. The best score is saved between launches.

| Key | Action |
| --- | --- |
| `2` or `3` | Move up |
| `4` or `5` | Move left |
| `6` or `0` | Move right |
| `8` or `9` | Move down |
| `F` | Pause or resume |
| `M`, `*`, or `0` after game over | Start a new game |
| `EXIT` | Exit the application |

Holding a direction key repeats it. The application refuses an immediate reversal into the snake's own body. If the screen saver activates during a game, Snake pauses and resumes after wake-up.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

