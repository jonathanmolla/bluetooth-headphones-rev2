# Bluetooth Headphones Rev 2: chip-down IS2083 radio

Revision 2 of my custom Bluetooth headphone electronics. Rev 1 used the Microchip BM83 pre-certified module. Rev 2 puts the bare **Microchip IS2083BM-232** Bluetooth audio SoC directly on the board, in a 0.5 mm-pitch BGA. The radio gets its own RF front end and a printed antenna on the same 70 × 32 mm four-layer board.

<p align="center">
  <img src="docs/images/main-board-3d-angle.png" alt="3D render of the Rev 2 main board" width="900">
</p>

| | |
| --- | --- |
| **Status** | Built, assembled in the earcup, and tested. All seven bench and system tests passed. |
| **Board** | 70 × 32 mm, 4 layers, 1.6 mm, KiCad 10 |
| **Key parts** | IS2083BM-232 Bluetooth SoC · TPA6130A2 headphone amp · STM32U031 controller |
| **Rev 1** | Module-based design, charging PCB, firmware and simulation: [jonathanmolla/bluetooth-headphones](https://github.com/jonathanmolla/bluetooth-headphones) |

**Jump to:** [Results](#results-at-a-glance) · [Board tour](#board-tour) · [How it works](#how-it-works) · [RF design](#rf-design) · [What changed from Rev 1](#what-changed-from-rev-1) · [Programming the radio](#programming-the-radio) · [Files](#repository-layout)

## Results at a glance

<p align="center">
  <img src="docs/images/results-summary.svg" alt="Measured receiver sensitivity, runtime and charge current against their targets" width="820">
</p>

| Test | Result | Pass |
| --- | --- | :---: |
| Transmit power | ≈ +10 dBm on low, middle and high channels; frequency and modulation within tester limits | ✅ |
| Receiver sensitivity | −85 dBm at BER ≤ 0.01 % (2 Mb/s EDR) | ✅ |
| Antenna match (in earcup) | S11 below −10 dB across 2.402–2.480 GHz (under 10 % of power reflected) | ✅ |
| Range | 5 min at 10 m line of sight, zero audible dropouts | ✅ |
| Audio output | 10 mW into 39 Ω per channel, no visible clipping, channels within 1 dB | ✅ |
| Battery life | ≤ 45 mA average playback current, ≥ 7 h runtime on a 400 mAh cell | ✅ |
| Charging | ≈ 79 mA constant current, then taper and charge-complete indication | ✅ |

Full methods for each test are in [docs/test-results.md](docs/test-results.md).

## Board tour

<p align="center">
  <img src="docs/images/board-map.svg" alt="Top of the main board with numbered callouts for each functional block" width="900">
</p>

The board is laid out left to right, from the user controls and low-speed parts to the RF section. The buttons, power input and STM32 sit on the left. The audio amplifier is in the middle. The radio, crystal, buck inductors and antenna are grouped on the right, near the earcup edge, which keeps the RF path short. The bare copper layout is in [docs/images/main-board.svg](docs/images/main-board.svg).

## How it works

```mermaid
flowchart LR
    PHONE([Phone]) -. "2.4 GHz Bluetooth" .-> ANT[Printed antenna<br/>ANT1]
    ANT --> MATCH[Match network<br/>R12 · C44 · C45]
    MATCH --> BT[IS2083 Bluetooth SoC<br/>decodes audio]
    BT -- "left and right analog audio" --> AMP[TPA6130A2<br/>headphone amp]
    AMP --> SPK([Left and right drivers])
    BTN[Buttons] --> MCU[STM32U031<br/>controller]
    MCU <-- "UART commands" --> BT
    MCU -- "I²C volume" --> AMP
    PWR[Charging and power PCB<br/>battery · USB-C · 3.0 V] ==> BT & AMP & MCU
```

1. **Radio.** The phone streams audio over Bluetooth. The IS2083 receives it through the printed antenna and turns it into left and right analog audio.
2. **Amplifier.** The TPA6130A2 drives the two 38 Ω headphone drivers.
3. **Controller.** The STM32 reads the buttons. It sends play/pause and pairing commands to the radio over UART and sets the volume over I²C.
4. **Power.** A separate charging and power PCB, carried over from Rev 1, charges the battery from USB-C and powers the main board.

## RF design

Moving from a pre-certified module to a bare chip means the board has to do the module's RF work: a controlled-impedance feed, a matching network and an antenna that works inside the earcup.

<p align="center">
  <img src="docs/images/rf-test-setup.svg" alt="RF path from the IS2083 to the antenna, showing where the RF tester and VNA connect at R12" width="900">
</p>

- **Feed line.** The 0.17 mm trace on the top layer is a first-pass 50 Ω line over a solid ground plane 0.10 mm below.
- **Match and test point.** R12 is a 0 Ω link in the feed. Removing it splits the path, so the radio and the antenna can each be measured separately on a 50 Ω port. C44 and C45 are unpopulated footprints that leave room to tune a pi-match.
- **Antenna.** ANT1 is a printed inverted-F antenna sized for this board outline and earcup. The area under it has no copper on any layer.

<p align="center">
  <img src="docs/images/stackup.svg" alt="Four-layer stackup: F.Cu, 0.10 mm prepreg, In1 GND, 1.24 mm core, In2 GND, 0.10 mm prepreg, B.Cu" width="700">
</p>

## What changed from Rev 1

| Area | Rev 1 | Rev 2 |
| --- | --- | --- |
| Bluetooth | BM83 module with built-in antenna | IS2083BM-232 bare chip, VFBGA-82, 16 MHz crystal |
| Radio power | Inside the module | Both IS2083 buck converters and RF decoupling on the main board |
| RF | Module antenna | 50 Ω feed, shared-port combiner and filter, pi-match footprints, printed IFA |
| Programming | Spring-contact BM83 fixture | Six on-board probe pads (TP1–TP6) |
| Unchanged | | STM32U031 controller, TPA6130A2 amplifier, buttons, headphone output, power-board harness |

## Programming the radio

The IS2083 is loaded with Microchip's turnkey firmware over UART through six probe pads on the right edge of the board (callout 12 above).

```mermaid
flowchart LR
    A[Power STM32 rail<br/>hold STM32 in reset] --> B[Strap TP1 low<br/>apply 5 V on TP4]
    B --> C[Reset radio<br/>TP6]
    C --> D[Flash with isUpdate<br/>UART on TP2 / TP3]
    D --> E[Release TP1<br/>power-cycle]
    E --> F[Verify rails, pair,<br/>test stereo playback]
```

| Pad | Function | Pad | Function |
| --- | --- | --- | --- |
| TP1 | Test-mode strap (P3_4) | TP4 | 5 V ADAP_IN test supply |
| TP2 | Radio UART RX (programmer TX) | TP5 | Ground |
| TP3 | Radio UART TX (programmer RX) | TP6 | Radio reset, active low |

The full procedure and configuration settings are in [hardware/main/README.md](hardware/main/README.md#wired-radio-programming).

## Schematics

| Sheet | Contents |
| --- | --- |
| [Top level](docs/schematics/root.svg) | Sheet hierarchy |
| [Bluetooth and audio](docs/schematics/bluetooth-and-audio.svg) | TPA6130A2 amplifier, headphone output, power-board connector J5 |
| [Radio](docs/schematics/radio.svg) | IS2083 SoC, crystal, buck converters, RF front end, antenna, test pads |
| [MCU and buttons](docs/schematics/mcu-and-buttons.svg) | STM32U031, SWD header, buttons |

## Design checks

KiCad 10.0.3: ERC 0 errors and 0 warnings. DRC 0 errors and 4 silkscreen warnings. 0 unrouted connections and 0 parity issues. See [docs/kicad-checks.md](docs/kicad-checks.md).

## Repository layout

```text
hardware/main/            KiCad 10 project: schematics, PCB, local symbol and footprint libraries
hardware/main/README.md   Board notes, RF build options and radio programming procedure
docs/test-results.md      Bench and system test results with methods
docs/kicad-checks.md      ERC / DRC and schematic–PCB parity results
docs/images/              3D renders, board map, RF and stackup figures
docs/schematics/          Schematic sheets exported as SVG
```

Open `hardware/main/Bluetooth Headphones Project.kicad_pro` in KiCad 10, and keep the project-local libraries next to it.

## Author and reuse

Project owner: [Jonathan Molla](https://github.com/jonathanmolla). See [NOTICE.md](NOTICE.md) before reusing the design files.
