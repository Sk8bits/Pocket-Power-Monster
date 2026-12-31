# Pocket Power Monster (GBP / GBC / MGBC)

A custom-designed power management board compatible with the **Game Boy Pocket (MGB)**, **Game Boy Color (GBC)**, and **Pocket Color (MGBC)**.  
It integrates 1S LiPo charging, a 5V boost converter, and an active low-voltage supervisor cutoff.

Available in multiple themed editions (**Gengar**, **Bulbasaur**,...)  the underlying power circuit is identical across all variants.

> **⚠️ Release Status:** Manufacturing files (**Gerbers + BOM**) are provided for personal/DIY builds only. Source CAD/schematic files are not included in this release.

## Features
- **1S LiPo Charging (USB-C Play & Charge)**
- **5V Boost Converter** to power the console
- **Active Low-Voltage Supervisor Cutoff** (cuts power before the battery's internal protection IC trips)
- **Themed Artwork Editions** with illuminated LED accents

## Compatibility & Batteries
- **⚠️ IPS Screens Only:** This board is designed **exclusively for consoles upgraded with an IPS screen**. It is **not** compatible with original OEM/stock screens.
- **Game Boy Pocket (MGB)** *(with IPS screen)*
- **Game Boy Color (GBC)** *(with IPS screen)*
- **Pocket Color (MGBC by MouseBitLabs)**
- **PoCo (NatalieTheNerd):** Same MGB form factor so it *should* fit, though I haven't personally tested it yet. Be the guinea pig and let me know!

### Recommended 1S LiPo Batteries
- **GBP / MGBC:** **102045** (fits nicely without fighting the shell)
- **GBC:** **103048** (best fit for the GBC shell)
- **Mandatory:** The battery **must** have an integrated **BMS / protection board**. Do *not* use bare, unprotected LiPo cells unless you really enjoy living dangerously.

## 🛒 Ordering PCBs

You can order the **Pocket Power Monster** directly from my PCBWay shared project pages *(Gerber downloads are disabled to keep the project protected)*:

- **Gengar Edition** *(Purple / ENIG)*  [Order on PCBWay](https://www.pcbway.com/project/shareproject/Pocket_Power_Monster_Gengar_Custom_Power_Board_GBP_GBC_MGBC_3aa21a70.html)
- **Bulbasaur Edition** *(Green / ENIG)*  [Order on PCBWay](https://www.pcbway.com/project/shareproject/Pocket_Power_Monster_Bulbasaur_Custom_Power_Board_GBP_GBC_MGBC_dd374085.html)
- **USB-C DC-In Board** *(Optional)*  [Order on PCBWay](https://www.pcbway.com/project/shareproject/Pocket_Power_Monster_Bulbasaur_Custom_Power_Board_GBP_GBC_MGBC_dd374085.html)

**General recommended settings (to match the photos):**
- **PCB Thickness:** **1.0 mm** *(strictly recommended for a sleek fit inside the shell, 1.2 mm / 1.6 mm work technically, but look bulky)*
- **Surface Finish:** **ENIG (Immersion Gold)**

## 📦 Bill of Materials (BOM) & Assembly

### Main Board
- **`BOM/Pocket Power Monster.csv`** 

> **Note on PCBWay Assembly (PCBA):**  
> If you choose to have your board assembled by PCBWay, check the PCB design you ordered first: **any LED footprint with a cutout/window in the soldermask must be marked as `DNP` (Do Not Populate)** and **hand-soldered upside down (reverse-mount)** so the light shines through the PCB.  
> *(Depending on the edition, `D2` is either mounted normally on top or reverse-mounted.)*

### 💡 LEDs & Color Customization
The exact LED references are included in the BOM as a **thin, low-profile 0603 SMD** baseline so the light diffuses cleanly through the PCB.

However, **However, follow your heart and experiment with other LED colors if you feel brave enough!"**
- **Recommended:** Grab a generic **0603 SMD LED assortment kit** (multiple colors). Flat, thin LEDs from cheap assortment kits actually diffuse **much better** through the PCB than taller name-brand Mouser LEDs.
- **My favorite swaps:** **Ice Blue** looks great instead of White (especially on the Bulbasaur edition), and **Pink** or **Purple** are awesome choices depending on your shell/PCB theme.

### USB-C DC-In Board
The USB-C connector and its CC resistors belong to the separate small PCB that replaces the original DC port on the GBP, GBC, and MGBC. Keep them separate when ordering or assembling.

## 🛒 Ordering PCBs
- **Recommended PCB thickness:** **1.0 mm** strictly recommended for a sleek shell fitment (1.2 mm / 1.6 mm work technically, but look bulky).
- Order directly via **PCBWay** *(add your PCBWay Shared Project link here — Gerber downloads are disabled to keep the project protected)*.

## Technical Notes & Validation

### Power Architecture
- **Battery Charging (Play & Charge):** Built around the **MCP73871** single-cell LiPo charger with power-path management (following the same proven charging concept as MouseBitLabs).
- **5V Boost Converter:** Uses the **TPS61092RSAR** fixed 5V boost converter, which features an **integrated soft-start** to limit inrush current at startup.
- **Low-Voltage Cutoff & Hysteresis:** Paired with a **TPS3839DBZ** voltage supervisor that cleanly cuts power at **3.1 V** (before the battery's internal protection IC trips) and prevents reboot loops with a **3.7 V** hysteresis threshold.

### Eliminating 12 kHz Audio Whine (Power Save Mode)
During testing, enabling **Power Save Mode (PSM)** on the boost converter caused an audible **~12 kHz switching whine** in the speaker at light loads.

**Solution:** Tying the boost converter's `SYNC` pin **HIGH** disables Power Save Mode and forces fixed-frequency PWM low-noise operation at **~800 kHz** well above the audible range. This completely eliminates the 12 kHz whine, especially noticeable with the MGBC's upgraded audio amplifier. *(Oscilloscope captures to be added soon.)*

### Separate Module: Smart Battery Indicator
The **Smart Battery Indicator** (Green = OK / Red = Low) is a **separate PCB** designed specifically for the **MGBC**, inspired by **NatalieTheNerd**'s *Safer Charge Battery Indicator* concept and driven via the MGBC's `TL331` output.

## ⚠️ Disclaimer
This project is shared **for educational and personal DIY purposes only**.

**Micro-soldering experience is required.** This is not a beginner-friendly project, assembling the board involves fine-pitch SMD components, leadless ICs, and **Lithium-Polymer (LiPo) batteries**, which are very unforgiving if you get sloppy. If you've never done micro-soldering before, practice on cheap SMD kits first.
- **LiPo Battery Safety:** Working with Lithium-Polymer (LiPo) batteries carries inherent risks (short circuit, overheating, fire). Always double-check polarity, verify for solder bridges with a multimeter before powering on, and never leave charging batteries unattended.
- **No Warranty:** The author is not responsible for any damage to your console, components, batteries, or property, nor for any personal injury resulting from the assembly or use of this design. **Build and use at your own risk.**
- **Third-Party Trademarks:** *Game Boy*, *Game Boy Pocket*, *Game Boy Color*, and *Pokémon* are registered trademarks of their respective owners. This is an unofficial, fan-made hardware project.

## Tools I Use
This is pretty much the minimum setup to do a clean job:
- **Hot Plate / Heating Platform:** **MECHANIC Breakthrough IX 5Ultra** (my main tool for soldering the SMD components)
- **Hot Air Station (optional, nice to have):** **YIHUA 959D-II (700W)** (handy as a backup or for quick touch-ups)
- **Soldering Station:** **YIHUA 982** (with fine precision tips, used with flux to touch up any light joints on IC pins)
- **Flux:** **Amtech NC-559** (10 cc, no-clean, halogen-free) don't be stingy with it
- **Tweezers:** **Anti-static precision tweezers** (ESD-safe)
- **Multimeter:** For checking solder bridges and voltages *before* plugging in a battery

*(Tip: You can also use a **stencil with solder paste** to make placing and reflowing the SMD parts even cleaner and faster—definitely a nice upgrade if you're building more than one board!)*
## Attribution & Credits
- **MouseBitLabs** — For sharing the **MGBC** project, which really struck a chord with me and sparked the desire to create something special (and whose charging circuit serves as the base here).
- **Pocket Power Monster Design** Inspired by **Froggo**'s *Frogulator* and **JakeMakes**'s custom regulators (*Sparking Mouse* and *Orb Power*).
- **Smart Battery Indicator (MGBC)** Inspired by **Froggo**'s *Game Boy Color Battery Indicator* and **NatalieTheNerd**'s *Safer Charge Battery Indicator* (adapted for the MGBC's `TL331` output).

## License
Personal, non-commercial DIY use only. You may order PCBs for yourself, but you may **not** sell assembled boards, kits, or redistribute these files commercially without permission.

## ☕ Support
If you find this project useful or want to support my future Game Boy mods, feel free to buy me a coffee!
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Sk8bits)
