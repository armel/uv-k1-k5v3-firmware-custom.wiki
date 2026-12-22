> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Bad-Apple/).

# Bad Apple

This page documents the `Bad Apple` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`Bad Apple` plays the whole Bad Apple!! film on the radio's screen: 3 min 39 s at 15 frames per second, without sound. It is a demonstration of what a paged app can do.

![A frame of the Bad Apple film on the radio screen](images/badapple.png)

The film loops. The app takes about 46 pages (`184 KiB`) of the app pool, nearly a quarter of it, so remove it first if you need room.

| Key | Action |
| --- | --- |
| `M` | pause or resume; the green LED stays on during a pause |
| `EXIT` | quit |

## Related pages

* [Writing an overlay app](./Writing-an-overlay-app)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
