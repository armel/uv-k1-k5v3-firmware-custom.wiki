> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Breakout/).

# Breakout

This page documents the `Breakout` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Breakout` is a compact brick-breaking game with 18 bricks, five starting balls, score, and level tracking. Clearing the wall starts the next level and awards an extra ball.

| Key | Action |
| --- | --- |
| `4` or `UP/LEFT` | Move the paddle left |
| `0` or `DOWN/RIGHT` | Move the paddle right |
| `M` | Pause or resume; after `GAME OVER`, start the prepared new game |
| `EXIT` | Exit the application |

Game progress is not retained after leaving the application.

If the screen saver activates during a game, Breakout pauses automatically and resumes after wake-up without advancing the ball or changing the game state.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

