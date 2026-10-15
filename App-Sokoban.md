> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Sokoban/).

# Sokoban

This page documents the `Sokoban` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Sokoban` is a push-box puzzle with 24 levels on a `10 × 6` board. Push every box onto a goal; boxes cannot be pulled or pushed through one another. The current level is saved, but the board position, move count, and undo history are not retained after exit.

| Key | Action |
| --- | --- |
| `2` / `4` / `6` / `8` | Move up / left / right / down; hold to repeat |
| `*` | Undo one move or push; up to 64 actions are retained |
| `0`, then `0` again within two seconds | Restart the current level |
| `3` / `9` | Select the previous / next level |
| `M` after winning | Skip the short win pause and start the next level |
| `EXIT` or `PTT` | Exit; `PTT` does not transmit |

Press `M` on the title screen to begin. After a solved level, the next one loads automatically after a short pause; undo during the pause cancels that transition.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

