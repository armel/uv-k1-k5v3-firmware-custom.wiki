> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Minesweeper/).

# Minesweeper

This page documents the `Minesweeper` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Minesweeper` is played on a `15 × 6` field containing 12 mines. The mines are placed only when the first tile is revealed, outside that tile and its neighbours, so the first move is always safe. Reveal every safe tile or correctly flag all 12 mines to win.

| Key | Action |
| --- | --- |
| `1`–`9` | Move the cursor in the corresponding keypad direction; `5` keeps it in place |
| `*` | Reveal the selected tile |
| `F` | Place or remove a flag on the selected hidden tile |
| `M`, `*`, or `0` on the title or after a game | Start a new game |
| `EXIT` | Exit the application |

The cursor wraps around at the edges, and holding a direction key repeats the movement. Flood opening automatically reveals the safe area around an empty tile. The status line shows the number of flags remaining; after a loss, it also exposes the mines and marks incorrect flags. Game progress is not retained after leaving the application.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

