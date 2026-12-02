# Bluetooth Headphones Rev 2: chip-down IS2083 radio

Revision 2 of my custom Bluetooth headphone electronics. Rev 1 used the Microchip BM83 pre-certified module. Rev 2 replaces it with the bare **Microchip IS2083BM-232** Bluetooth audio SoC in a 0.5 mm-pitch BGA, plus a custom RF front end and a printed inverted-F antenna on the same 70 × 32 mm four-layer main board.

Rev 1 (module-based design, power board, firmware, simulation): [jonathanmolla/bluetooth-headphones](https://github.com/jonathanmolla/bluetooth-headphones)

## Measured results

The assembled board was tested installed in the earcup. Methods and details: [docs/test-results.md](docs/test-results.md).

| Test | Result |
| --- | --- |
| Transmit power | ≈ +10 dBm on low, middle and high channels; frequency and modulation within tester limits |
| Receiver sensitivity | −85 dBm at BER ≤ 0.01 % (2 Mb/s EDR) |
| Antenna match (in earcup) | S11 < −10 dB across 2.402–2.480 GHz (< 10 % reflected power) |
| Range | 5 min at 10 m line of sight, zero audible dropouts |
| Audio output | 10 mW into 39 Ω per channel, no visible clipping, channels within 1 dB |
| Playback current / runtime | ≤ 45 mA average, ≥ 7 h on a 400 mAh cell |
| Charging | ≈ 79 mA CC phase, taper and charge-complete indication |

## What changed from Rev 1

| Area | Rev 1 | Rev 2 |
| --- | --- | --- |
| Bluetooth | BM83 module (integrated antenna) | IS2083BM-232 chip-down, VFBGA-82, 16 MHz crystal |
| Power for radio | Module-internal | Both IS2083 buck networks, analog and RF decoupling on the main board |
| RF | Module antenna | 50 Ω feed (0.17 mm on F.Cu over In1.Cu), shared-port combiner/filter, pi-match footprints (R12, C44, C45), printed IFA ANT1 with four-layer keep-out |
| Programming | Spring-contact BM83 fixture | Six on-board probe pads (TP1–TP6) for UART programming in test mode |
| Unchanged | | STM32U031 controller, TPA6130A2 amplifier, buttons, headphone output, power-board harness |

## System architecture

```mermaid
flowchart LR
    SRC[Bluetooth source] -. 2.4 GHz .-> ANT[Printed IFA ANT1]
    ANT --> MATCH[Pi-match R12 / C44 / C45]
    MATCH --> RF[RF combiner and filter]
    RF --> BT[IS2083BM-232 SoC]
    XTAL[16 MHz crystal] --> BT
    BT --> AMP[TPA6130A2 amplifier]
    AMP --> HP[Left and right drivers]
    MCU[STM32U031 controller] <-. UART .-> BT
    MCU -. I2C .-> AMP
    BTN[Buttons] --> MCU
    PWR[Rev 1 charging and power PCB] --> BT
    PWR --> AMP
    PWR --> MCU
```

## Repository layout

```text
hardware/main/        KiCad 10 project: schematics (root, Radio, Audio, MCU), PCB, local libraries
hardware/main/README.md   Board notes, RF build options and wired radio programming procedure
docs/test-results.md  Bench and system test results with methods
docs/kicad-checks.md  ERC/DRC and schematic–PCB parity results
```

Open `hardware/main/Bluetooth Headphones Project.kicad_pro` in KiCad 10, and keep the project-local symbol and footprint libraries next to it.

## Design checks

KiCad 10.0.3: ERC 0 errors and 0 warnings. DRC 0 errors and 4 silkscreen warnings. 0 unrouted connections and 0 parity issues. See [docs/kicad-checks.md](docs/kicad-checks.md).

## Author and reuse

Project owner: [Jonathan Molla](https://github.com/jonathanmolla). See [NOTICE.md](NOTICE.md) before reusing the design files.
