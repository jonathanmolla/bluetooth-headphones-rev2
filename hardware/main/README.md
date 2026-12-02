# Bluetooth Headphones Rev 2

Open **Bluetooth Headphones Project.kicad_pro** in KiCad 10. The root schematic contains the existing STM32 and audio sections plus the new **Radio** subsheet. Keep the project-local symbol and footprint libraries beside the project file.

## Design

This version uses the saved 70 × 32 mm, four-layer main board as its starting point. The STM32U031, TPA6130A2, buttons, headphone output, and power-board harness follow the original design. U3 is now the Microchip **IS2083BM-232**, with its external 16 MHz crystal, both buck networks, analog and RF decoupling, UART programming access, and printed inverted-F antenna ANT1.

The RF combiner and filter use the manufacturer’s shared-port circuit. The F.Cu feed is routed at 0.17 mm as a first-pass 50 Ω target over In1.Cu, using the saved 1.6 mm stackup and 0.10 mm top dielectric. The antenna is a starting geometry for the existing PCB outline and earcup. Keep the no-copper area under ANT1 on all four layers. For the first build use 0 Ω at R12 and leave C44 and C45 unpopulated. R12 pad 2 is the antenna-side node for a conducted antenna measurement with R12 removed.

Treat this as a prototype for RF tuning and hardware bring-up. Check the controlled-impedance width against the fabricator’s actual copper and dielectric. Have the fabricator and assembler confirm the 0.5 mm BGA package, 0.20 mm finished holes with 0.40 mm via lands, and the filled-and-capped drill flags on via-in-pad locations. Review the soldermask and stencil with the assembler. Measured RF, range, audio, battery and charging results are in [docs/test-results.md](../../docs/test-results.md).

## Wired radio programming

Use the Microchip IS2083 turnkey firmware and Configuration Tool for **Host MCU mode**, **Power ON by UART Command**, and **single-ended analog audio**. Confirm the supplied programming image and protocol version match the existing STM32 firmware before pairing. The six probe pads are grouped on the right side of the main PCB.

| Pad | Function |
| --- | --- |
| TP1 | IS2083 test-mode strap P3_4 |
| TP2 | IS2083 UART RX, programmer TX |
| TP3 | IS2083 UART TX, programmer RX |
| TP4 | 5 V ADAP_IN test-mode supply |
| TP5 | Common ground |
| TP6 | IS2083 reset, active low |

Power the existing STM32 rail as designed and hold the STM32 in reset during the radio UART session to avoid contention. Strap TP1 low at IS2083 startup or reset while applying the 5 V ADAP_IN test supply. Use 3.0–3.3 V UART logic compatible with the radio I/O rail and Microchip’s isUpdate tool. Release TP1 and reset or power-cycle for application mode. Verify the radio rails before testing pairing and stereo playback. Sweep the antenna in the complete earcup, with the driver, battery, and wiring in position.

## References

- [Microchip IS2083BM datasheet and software](https://www.microchip.com/en-us/product/is2083)
- [Microchip AN3081 chip-down hardware and test procedures](https://www.microchip.com/en-us/tools-resources/reference-designs/is2083-chipdown-reference-design-package)
- [TI PCB inverted-F antenna design guidance](https://www.ti.com/lit/an/swru120d/swru120d.pdf)
