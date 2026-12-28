# Pocket Power Board (GBP / GBC / MGBC)

A custom-designed power management board compatible with the **Game Boy Pocket (MGB)**, **Game Boy Color (GBC)**, and **Pocket Color (MGBC)**.  
It integrates 1S LiPo charging, a 5V boost converter, and an active low-voltage supervisor cutoff.

Available in multiple themed editions (**Gengar**, **Bulbasaur**, **Mew**, and **Pikachu**) — the underlying power circuit is identical across all variants.

> **⚠️ Release Status:** Manufacturing files (**Gerbers + BOM**) are provided for personal/DIY builds only. Source CAD/schematic files are not included in this release.

## Features
- **1S LiPo Charging (USB-C Play & Charge)**
- **5V Boost Converter** to power the console
- **Active Low-Voltage Supervisor Cutoff** (cuts power before the battery's internal protection IC trips)
- **Themed Artwork Editions** with illuminated LED accents

## Compatibility
- **Game Boy Pocket (MGB)**
- **Game Boy Color (GBC)**
- **Pocket Color (MGBC by MouseBitLabs)**
- **PoCo (NatalieTheNerd):** Likely compatible (same MGB form factor), **not yet tested** — feedback from builders is welcome!
- **Battery:** 1S LiPo battery (tested with a 900 mAh cell)


### Recommended 1S LiPo Batteries
- **Game Boy Pocket / Pocket Color (MGBC):** **102045** LiPo battery (best fit for the shell)
- **Game Boy Color (GBC):** **103048** LiPo battery (best fit for the shell)
- **⚠️ Mandatory:** Whichever model you choose, the battery **must have an integrated protection circuit / BMS** (protection board against over-discharge, over-charge, and short circuits). Do **not** use bare/unprotected LiPo cells.

## What's Included
- `/Gerbers` — Production-ready Gerber `.zip` files for each edition (`Gengar`, `Bulbasaur`, `Mew`, `Pikachu`)
- `/BOM` — Shared Bill of Materials (`.csv`)

## Technical Notes & Validation

### Power Architecture
- **Battery Charging (Play & Charge):** Built around the **MCP73871** single-cell LiPo charger with power-path management (following the same proven charging concept as MouseBitLabs).
- **5V Boost Converter:** Uses the **TPS61092RSAR** fixed 5V boost converter, which features an **integrated soft-start** to limit inrush current at startup.
- **Low-Voltage Cutoff & Hysteresis:** Paired with a **TPS3839DBZ** voltage supervisor that cleanly cuts power at **3.1 V** (before the battery's internal protection IC trips) and prevents reboot loops with a **3.7 V** hysteresis threshold.

### Eliminating 12 kHz Audio Whine (Power Save Mode)
During testing, enabling **Power Save Mode (PSM)** on the boost converter caused an audible **~12 kHz switching whine** in the speaker at light loads.

**Solution:** Tying the boost converter's `SYNC` pin **HIGH** disables Power Save Mode and forces fixed-frequency PWM low-noise operation at **~800 kHz**—well above the audible range. This completely eliminates the 12 kHz whine, especially noticeable with the MGBC's upgraded audio amplifier. *(Oscilloscope captures to be added soon.)*

### Separate Module: Smart Battery Indicator
The **Smart Battery Indicator** (Green = OK / Red = Low) is a **separate PCB** designed specifically for the **MGBC**, inspired by **NatalieTheNerd**'s *Safer Charge Battery Indicator* concept and driven via the MGBC's `TL331` output.

## ⚠️ Disclaimer
This project is shared **for educational and personal DIY purposes only**.

- **LiPo Battery Safety:** Working with Lithium-Polymer (LiPo) batteries carries inherent risks (short circuit, overheating, fire). Always double-check polarity, verify for solder bridges with a multimeter before powering on, and never leave charging batteries unattended.
- **No Warranty:** The author is not responsible for any damage to your console, components, batteries, or property, nor for any personal injury resulting from the assembly or use of this design. **Build and use at your own risk.**
- **Third-Party Trademarks:** *Game Boy*, *Game Boy Pocket*, *Game Boy Color*, and *Pokémon* are registered trademarks of their respective owners. This is an unofficial, fan-made hardware project.

## Credits & Inspirations
- **MouseBitLabs** — Huge thanks for the incredible **MGBC** project! The power/charging architecture of this board builds upon their original circuit design.
- **NatalieTheNerd** — The separate smart battery indicator logic was inspired by her *Safer Charge Battery Indicator* concept, adapted for the MGBC using the `TL331` output.

## License
Personal, non-commercial DIY use only. You may order PCBs for yourself, but you may **not** sell assembled boards, kits, or redistribute these files commercially without permission.
