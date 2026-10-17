> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki/App-Resistor/).

# Resistor

This page documents the `Resistor` overlay application for the experimental `Labs` edition. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps-labs), then launch it from `F + 7`.

> [!NOTE]
> Navigation follows `SetNav`: use `UP` / `DOWN` on UV-K5 or `LEFT` / `RIGHT` on UV-K1. In the controls below, `UP/LEFT` and `DOWN/RIGHT` refer to these equivalent keys.

`Resistor` is an IEC 60062 colour-code calculator for 3-, 4-, 5-, and 6-band resistors. It shows the resistance with an SI prefix, the tolerance, the temperature coefficient for a 6-band resistor, and a drawing of the resistor with its selected colours. Beneath every band, the screen identifies the colour with a three-letter code and shows the contribution of digit and multiplier bands.

The application does not use the radio receiver or transmitter.

| Key | Action |
| --- | --- |
| `UP/LEFT` or `DOWN/RIGHT` | Select the previous or next band; hold to repeat |
| `*` | Select the next valid colour for the current band; hold to repeat |
| `F`, then `*` | Select the previous valid colour; hold `*` to repeat |
| `F` | Arm the previous-colour action for the next `*`; press `F` again to cancel |
| `0`–`9` | Set the current band to that colour code, then select the next band |
| `M` | Change the band count: 3 → 4 → 5 → 6 → 3 |
| `EXIT` | Save the current resistor and exit the application |

Each band offers only colours valid for its role. Digit bands allow black through white. The multiplier runs from ×1 through ×10⁹, plus gold for ×0.1 and silver for ×0.01. Tolerance and temperature-coefficient choices follow IEC 60062:2016.

Number keys provide a quick way to enter a known value. For example, on a 4-band resistor, pressing `4`, `7`, then `2` selects yellow, violet, and red for `4.7 kΩ`. A number that is not valid for the selected band is ignored.

Changing between 4 and 5 bands preserves the represented value by adding or removing a zero digit and adjusting the multiplier. A 3-band resistor has an implicit tolerance of `±20%`. The selected band count and colours are saved when the application exits and restored on the next launch.

## Colour abbreviations

| Code | Colour | Code | Colour | Code | Colour |
| --- | --- | --- | --- | --- | --- |
| `BLK` | Black | `YEL` | Yellow | `GRY` | Grey |
| `BRN` | Brown | `GRN` | Green | `WHT` | White |
| `RED` | Red | `BLU` | Blue | `GLD` | Gold |
| `ORG` | Orange | `VIO` | Violet | `SLV` | Silver |

## Related pages

* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
* [UV Studio](./UV-Studio#apps-labs)
* [Recent changes](./Recent-changes)
