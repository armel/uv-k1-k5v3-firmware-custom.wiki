> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Cube3D/).

# Cube3D

This page documents the `Cube3D` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Cube3D` renders rotating 3D objects across the complete display. Ten shapes are available: cube, octahedron, tetrahedron, diamond, icosahedron, cuboctahedron, hexagonal prism, pentagonal gem, globe, and dodecahedron. Wire mode draws every edge and dots the far side for depth; solid mode removes hidden back-facing edges. The globe uses a dedicated latitude/longitude renderer.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Increase/decrease rotation speed (`1`–`16`) |
| `F`, then `UP/LEFT` or `DOWN/RIGHT` | Zoom in/out through eight levels (`62.5%`–`150%`) |
| `1`–`9` | Select a shape directly; `9` selects the globe |
| `*` | Select the next shape |
| `F`, then `*` | Toggle wire/solid hidden-line rendering |
| `F` | Arm or cancel the modified action for the next navigation key or `*` |
| `0` | Reset the orientation and zoom |
| `M` | Pause or resume |
| `EXIT` | Exit the application |

The dodecahedron is shape 10 and is reached with `*` after the globe. The status line shows the current shape, the `F` indicator while a modified action is armed, and `PAUSE` when stopped. Shape, speed, zoom, and rendering mode return to their defaults each time the app is launched.

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)

