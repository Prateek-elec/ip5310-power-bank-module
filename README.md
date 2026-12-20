<div align="center">

<img src="docs/banner.png" alt="IP5310 power bank module" width="100%"/>

**A 30 × 30 mm single-cell Li-ion power module: it charges the battery from 5 V, boosts it back to 5 V output, and makes 3.3 V. It uses an IP5310 power-bank SoC, two TPS631000 buck-boost converters, a 4-LED fuel gauge and an on/off button.**

![IP5310](https://img.shields.io/badge/IP5310-power%20bank%20SoC-16a34a?style=for-the-badge)
![TPS631000](https://img.shields.io/badge/TI-TPS631000-c00000?style=for-the-badge)
![Battery](https://img.shields.io/badge/battery-1S%20Li--ion-0ea5e9?style=for-the-badge)
![EasyEDA](https://img.shields.io/badge/EasyEDA-Pro-1677FF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge)

</div>

---

<img src="docs/pcb_layout.png" alt="PCB layout of the power bank module" width="100%"/>
<sub>+5 V in / out pads on the left, battery and 3.3 V pads on the right, IP5310 (U1) in the centre with its 1 µH inductor, the two TPS631000 converters at the top, and the button and LEDs at the bottom.</sub>

## What it is

A drop-in power module for small battery-powered projects such as handhelds, sensors and ESP32 gadgets. Connect one Li-ion / LiPo cell, and the board:

1. **charges** the cell from a 5 V input (USB),
2. **boosts** the cell back up to a regulated **5 V output**, and
3. makes **3.3 V** for a microcontroller.

The output keeps running while it charges. Four LEDs show the charge level, and one button turns the output on and off.

## How it works

```text
 +5V_IN ──► IP5310 (U1) ──── 1 µH (L1) ────► BATT+  (1S Li-ion, 4.2 V)
            switch-mode charger │                 │
            + synchronous boost │                 ├─ NTC (RT1, 100 kΩ) battery temperature
                                ▼                 │
                             +5V_OUT ─────────────┼──► TPS631000 (U3) ──► 3V3
                                                  └──► TPS631000 (U2) ──► 3V3
            LED1–LED4: battery level    SW1: on / off / torch key
```

- **IP5310** (Injoinic) is a single-chip power-bank controller that does all of this:
  - a switch-mode Li-ion charger and a synchronous 5 V boost converter, sharing one 1 µH inductor;
  - the fuel gauge driving the 4 LEDs;
  - key handling for the button;
  - battery protection.

  `VSET` is tied to BATT+ through R1 (0 Ω), which selects the 4.2 V cell voltage. An NTC (RT1, 100 kΩ B3950, with R2 82 kΩ) lets it monitor battery temperature.
- **2 × TPS631000** (TI) buck-boost converters make 3.3 V from the 5 V rail. Each uses a 470 nH inductor and a 560 kΩ / 100 kΩ feedback divider. Being buck-boost, they keep 3.3 V regulated across the whole input range.
- **Decoupling:**
  - 3 × 22 µF on the battery;
  - 3 × 22 µF on the 5 V output;
  - 2 × 10 µF on the 5 V input;
  - 22 µF + 22 µF + 10 µF on each 3.3 V rail.

## Pads

| Pad | Signal |
|---|---|
| +5V_IN | 5 V input for charging (from USB) |
| +5V_OUT | Boosted 5 V output |
| 3V3 / 3.3V | 3.3 V output |
| BATT+ | Li-ion cell positive |
| GND, GND1, GND2 | Ground |

## Specs

| | |
|---|---|
| Size | 30 × 30 mm, 2-layer, 4 corner mounting holes |
| Battery | 1 cell Li-ion / LiPo, 4.2 V charge |
| Outputs | 5 V (boost) and 3.3 V (buck-boost) |
| Indicators | 4-LED fuel gauge, push button |
| Protection | Battery NTC, IP5310 built-in charge / discharge protection |

## Schematic

<img src="docs/schematic.png" alt="Schematic of the power bank module" width="100%"/>

## Files

| File | What |
|---|---|
| [`easyeda/ip5310-power-bank-module.epro2`](easyeda/ip5310-power-bank-module.epro2) | Full EasyEDA Pro project (schematic + PCB). Open it in EasyEDA Pro to export Gerbers, pick-and-place or 3D. |
| [`BOM.csv`](BOM.csv) | Bill of materials with LCSC part numbers |
| [`docs/`](docs) | Schematic and layout images |

## Status and next revision

The design is complete and the board has not been manufactured yet. Planned for the next revision:

- An on-board **USB-C connector**. This revision takes 5 V on pads; the IP5310's VBUS and CC pins are left unused.
- Charge current set with a resistor on **RSET** (left at the default).

## Applications

- Power bank or UPS module for small devices
- Battery + 5 V + 3.3 V supply for portable IoT products
- Reference for IP5310 power path layout

## FAQ

<details><summary><b>What does the IP5310 do?</b></summary>

It charges a single Li-ion cell and boosts it to 5 V with a fuel-gauge LED driver, all in one chip.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **IP5310 power bank PCB** · **1S power bank module** · **Li-ion 5V boost board** · **TPS631000 buck-boost** · **battery module EasyEDA**.


## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/usb-c-lipo-charger-pcb/main/docs/banner.png" alt="USB-C LiPo charger"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb">USB-C LiPo charger</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/esp-devboard-prateek"><img src="https://raw.githubusercontent.com/Prateek-elec/esp-devboard-prateek/main/docs/banner.png" alt="ESP32-C3 dev board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/esp-devboard-prateek">ESP32-C3 dev board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

## License

MIT, see [LICENSE](LICENSE).

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=IP5310%20power%20bank%2C%20open%20source%20on%20GitHub&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fip5310-power-bank-module)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fip5310-power-bank-module)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

Designed by Prateek Sarkar, freelance PCB designer · [Need a board like this? Get in touch](mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry) · [More projects](https://github.com/Prateek-elec)

</div>
