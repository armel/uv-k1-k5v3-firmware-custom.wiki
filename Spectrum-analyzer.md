> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/Spectrum-analyzer/).

# Spectrum analyzer

Since `v8.0.0`, the spectrum analyzer is an [overlay app](./Overlay-apps) named `Spectrum`. Install it with [UV Studio](./UV-Studio#apps) before you use its shortcuts. The screens and the controls are the same as before. The first time it runs, it takes over the settings of the former built-in analyzer.

## Spectrum Sweep screen

Open the analyzer with:

* `F` + `5 NOAA`
* the app launcher, `F + 7`

The current VFO or memory frequency will be the **_center frequency_** of the spectrum sweep.

![Spectrum in MANUAL mode with the trigger line](images/spectrum-manual.png)

![Spectrum in AUTO mode](images/spectrum-auto.png)

| Position | Content |
| --- | --- |
| top left | the trigger mode; in `MANUAL`, the measured level and the trigger level |
| under it | the number of bars, then the step between two bars |
| top centre | the frequency of the strongest signal in the sweep |
| top right | the modulation and the receiver bandwidth |
| dotted line | the trigger level |
| bottom | the lower limit, the scrolling step, and the upper limit |

The spectrum analyzer can also be used with [**ScnRng** mode](./Scanning#scan-frequency-range-function). It then sweeps the range between the two limits, and the width of the range replaces the scrolling step at the bottom of the screen:

![Spectrum on a ScnRng range from 145 to 146 MHz](images/spectrum-scnrng.png)

In this mode, the keys that change the window (`4`, `5`, `UP`, and `DOWN`) do not move it.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 V3 or `LEFT` / `RIGHT` on UV-K1.

> [!NOTE]
> - `PTT` opens detail monitoring for the frequency shown at the top of the screen, and does not transmit
> - with `ScnRng`, the blacklist is limited to 15 frequencies

> [!NOTE]
> The UV-K1 and the UV-K5 V3 use the `BK4829` receiver. Levels and gain values are not comparable with those of the UV-K5 V1 / V2, built around the `BK4819`. If `AUTO` cannot settle on your local noise floor, use `MANUAL` and set the trigger yourself.

### Trigger modes: AUTO vs MANUAL

Short-press `M` to toggle between **AUTO** and **MANUAL** trigger modes. The top-left indicator shows the active mode:

- **`A:NORM`** / **`A:WEAK`** / **`A:STRG`** — AUTO mode. The squelch trigger level tracks the measured noise floor using a sensitivity profile:
  - `WEAK` — +12 dB above noise floor (least sensitive, fewer false openings)
  - `NORM` — +8 dB (default)
  - `STRG` — +5 dB (most sensitive)
  
  A direction arrow is appended to the label to show the current sweep direction:
  - `>` — sweep going left → right
  - `<` — sweep going right → left
  
  Example: `A:NORM>` means AUTO / Normal sensitivity, sweeping to the right.

- **`M <rssi>/<trig>`** — MANUAL mode. You set the squelch trigger level yourself with `*` / `F`, and the vertical scale (`dbMax`) with `3` / `9`. The trigger changes in predictable `1 dB` steps.

Long-press `M` to **reset the spectrum analyzer to its default settings**.

### Saving settings on exit

When you leave the **Spectrum Sweep** screen with `EXIT`, the spectrum analyzer writes its persistent settings to flash. The next time you open the analyzer, these values are restored:

- frequency step between bars (`1` / `7`)
- number of bars / channels (`4`)
- receiver bandwidth used while monitoring a signal (`6`)
- trigger mode, **AUTO** or **MANUAL** (`M` short)
- AUTO sensitivity profile, **WEAK** / **NORM** / **STRG** (`3` / `9` in AUTO mode)
- squelch trigger level (`*` / `F`) — restored in **MANUAL** mode; in **AUTO** the trigger is recomputed from the noise floor each time you open the analyzer

Starting the spectrum analyzer from `ScnRng` mode does not overwrite the saved scan step or bar-count preference; the active scan range still defines the sweep span.

The vertical scale (`dbMax`, `3` / `9` in MANUAL) is **not** persisted: it is reset to the default display window every time the analyzer is opened. The current sweep frequency/window, the `UP` / `DOWN` scrolling step, modulation type, backlight toggle, temporary blacklist, and detail-monitor register adjustments (`LNAs`, `LNA`, `PGA`) are also not saved by this `EXIT` action. If you are on the **Detail Monitor** screen, `EXIT` first returns to the sweep screen; press `EXIT` again from there to save and leave the analyzer.

### Spectrum Sweep controls

| Key | Function |
| --- | --- |
| `1` / `7` | Increase / decrease frequency step between bars |
| `2` / `8` | Increase / decrease the frequency step used when scrolling with `UP` / `DOWN` |
| `3` / `9` | In MANUAL: adjust `dbMax` (vertical scale) · In AUTO: cycle sensitivity profile (`WEAK` ↔ `NORM` ↔ `STRG`) |
| `4` | Toggle the number of bars (channels) in the graph |
| `5` | Frequency input for the lower sweep frequency (value in **MHz**, `*` = decimal point) |
| `6` | Toggle receiver bandwidth |
| `0` | Toggle modulation type (FM / AM / USB) |
| `*` / `F` | Increase / decrease squelch trigger level in `1 dB` steps — takes effect in **MANUAL**; in **AUTO** the auto-tracker overrides it on the next sweep |
| `M` short | Toggle AUTO / MANUAL trigger mode |
| `M` long | Reset spectrum analyzer to defaults |
| `UP` / `DOWN` | Shift the sweep window up / down in frequency · **During RX**: stop reception and resume the sweep in the chosen direction |
| `Side button 1️⃣` | Exclude the current frequency from the spectrum scan |
| `Side button 2️⃣` | Toggle backlight |
| `PTT` | Switch to **detail monitoring** of the frequency shown at the top of the screen |
| `EXIT` | Save persistent spectrum settings, then return to the previous screen / function |

> [!TIP]
> The sweep alternates direction on each full cycle to reduce directional bias. The `<` / `>` indicator next to `A:xxxx` lets you see at a glance which half of the sweep is currently active.

> [!NOTE]
> In MANUAL mode, the spectrum curve is drawn without cosmetic smoothing. This makes narrow peaks line up more closely with the raw RSSI used by the squelch detector.

## Detail Monitor screen

This screen stays on one frequency and measures its level continuously.

![Detail Monitor on 145.075 MHz](images/spectrum-detail.png)

| Element | Meaning |
| --- | --- |
| gauge | the current level; the taller vertical mark is the trigger level |
| `S: 6  -88 dBm` | the level in S units and in `dBm` |
| `LNAs`, `LNA`, `PGA` | the gain of each receiver stage, in `dB` |

### Detail Monitor controls
* `M` - scrolls through the parameters displayed at the bottom of the screen, which can be adjusted with the `UP` and `DOWN` buttons
   * LNAs - Short Low Noise Amplifier
   * LNA - Low Noise Amplifier
   * PGA - Programmable Gain Amplifier
* `Side button 1️⃣` - toggle **monitor mode** (forces the squelch open so you can hear the tuned frequency continuously)
* `EXIT` - exits to the previous screen of the spectrum analyzer

> [!NOTE]
> `LNAs` / `LNA` / `PGA` are **live diagnostic values**, not saved settings. They are driven by the receiver's AGC and are not persisted on exit.

## Related pages

* [Getting started](./Getting-started)
* [Scanning](./Scanning)
* [Button functions](./Button-functions)
* [Radio operation](./Radio-operation)
* [Troubleshooting](./Troubleshooting)
