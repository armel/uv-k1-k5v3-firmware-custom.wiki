> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-AF-Scope/).

# AF Scope

This page documents the `AF Scope` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

`AF Scope` examines the demodulated audio produced by the BK4829 receiver. It is an audio oscilloscope and steady-tone tuner, not an RF spectrum analyzer: its signal path is antenna → BK4829 demodulator → audio output → PA4 ADC. Use [Spectrum3D](./App-Spectrum3D) to inspect a swept RF range.

![AF Scope showing a steady audio tone](images/afscope.png)

## Views

| View | Purpose |
| --- | --- |
| `SCOPE` | Triggered waveform with selectable timebase, automatic or manual gain, peak-to-peak level, DC value, frequency counter, peak detection, and optional persistence |
| `TUNE` | Large steady-tone frequency readout, stability indication, and a tuning needle relative to the nearest known tone |

In `SCOPE`, the timebase ranges from `0.8` to `13 ms/div` and gain from `AUTO` to `×16`. In `TUNE`, a clean steady tone from approximately `300 Hz` to `6 kHz` can be compared with known call, data, or signaling tones. Voice, noise, FSK, or two simultaneous tones deliberately show no stable TUNE reading.

## Controls

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

| Key | Action |
| --- | --- |
| `M` | Switch `SCOPE` → `TUNE` → hand off to AF Spectro |
| navigation keys | Change the timebase in `SCOPE` or the tuning-needle span in `TUNE` |
| hold `*` | Freeze the current display; changing views still uses the held samples |
| `1` | Switch the receive-audio path between `STD` and `RAW` |
| `2` | Turn speaker audio on/off |
| `3` | Select `AUTO`, `×1`, `×2`, `×4`, `×8`, or `×16` scope gain |
| `4` | Select rising or falling trigger edge |
| `5` | Turn trace persistence on/off |
| `0` | Clear persistence |
| `EXIT` | Save settings and exit |

`STD` keeps the normal demodulator output and receive filters. `RAW` removes the audio high-pass, low-pass, de-emphasis, and AFC where applicable; in FM it also selects discriminator bypass. The app restores all changed receiver registers when it exits.

The status bar shows `RAW` when that path is active, a freeze symbol while the display is held, a clipping symbol when samples reach the ADC limits, and the speaker icon while audio is enabled. View, path, speaker, timebase, gain, trigger edge, persistence, and TUNE span are saved.

## Uses and limits

AF Scope can display call tones, DTMF, CW beat notes, AFSK cycles, clipping, DC shift, jitter, and the time structure of data bursts. Its frequency accuracy follows the radio's internal MCU clock and can therefore have roughly a `±1%` absolute error; relative comparisons on the same radio are more reliable.

The app does not identify or decode protocols, measure calibrated deviation/voltage, record audio, stream samples over USB, or transmit. On the last view, `M` starts [AF Spectro](./App-AF-Spectro) and carries the selected audio path and speaker state with it. A missing or incompatible AF Spectro app is reported without losing AF Scope's state.

## Related pages

* [AF Spectro](./App-AF-Spectro)
* [Spectrum3D](./App-Spectrum3D)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [Recent changes](./Recent-changes)
