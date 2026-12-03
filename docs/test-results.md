# Rev 2 bench and system test results

Results from the assembled Rev 2 main board using the IS2083BM-232 chip-down radio. Unless noted, the board, battery and driver were installed in the earcup.

## Summary

| Test | Result | Pass criterion | Status |
| --- | --- | --- | --- |
| [Transmitter](#transmitter) | About +10 dBm on low, middle and high channels; frequency and modulation within limits | Within RF tester limits | Pass |
| [Receiver sensitivity](#receiver-sensitivity) | −85 dBm at ≤ 0.01 % BER (2 Mb/s EDR) | BER ≤ 1 in 10,000 | Pass |
| [Antenna match](#antenna-match) | Worst-case S11 below −10 dB, 2.402–2.480 GHz | < 10 % reflected power across band | Pass |
| [Bluetooth range](#bluetooth-range) | 5 min at 10 m, zero audible dropouts | No dropouts at 10 m | Pass |
| [Audio output](#audio-output) | 10 mW into 39 Ω per channel, channels within 1 dB | No visible clipping, balanced channels | Pass |
| [Battery life](#battery-life) | ≤ 45 mA average playback current; ≥ 7 h runtime | ≥ 7 h playback | Pass |
| [Charging](#charging) | ≈ 79 mA constant current, then taper and charge-complete | Expected CC/CV profile | Pass |

## Transmitter

The radio put out about **+10 dBm** on the low, middle and high Bluetooth channels. Its frequency and modulation were within the tester's limits.

- R12 removed; a Bluetooth RF tester was connected to R12 pad 1 (`RF_OUT`, radio side) through a calibrated 50 Ω coax cable.
- Microchip's RF test mode was used to measure output power on all three channels, then test packets were sent to check frequency and modulation.

## Receiver sensitivity

The radio could read a signal as weak as **−85 dBm** with no more than one bit error per 10,000 bits (BER ≤ 0.01 %).

- Same conducted connection as the transmitter test; 2 Mb/s EDR packets were sent into the radio.
- The signal level was lowered in steps, and the weakest level that still met the error limit was recorded.

## Antenna match

With the board, battery and driver installed in the earcup, **less than 10 % of the RF power reflected** back across the Bluetooth band.

![RF path and test connections](images/rf-test-setup.svg)

- The radio was isolated (R12 removed), and a calibrated VNA swept the printed inverted-F antenna ANT1 and its matching network from R12 pad 2 (`ANT_FEED`) across 2.402–2.480 GHz.
- The sweep was saved, and the worst point stayed below −10 dB S11. A return loss of 10 dB corresponds to 10 % reflected power.

## Bluetooth range

The headphones played for **five minutes at 10 m with zero audible dropouts**.

- The phone stayed in a fixed position with clear line of sight while playback was timed. The headphones were worn, and the wearer turned their head during the test.

## Audio output

Both channels delivered **10 mW into 39 Ω** without visible clipping, and their output levels were **within 1 dB** of each other.

- The same 1 kHz tone was played on both channels, with a separate 39 Ω dummy load on each output.
- Oscilloscope waveforms showed about 0.625 V RMS per channel: (0.625 V)² / 39 Ω ≈ 10.0 mW.

## Battery life

The headphones drew **45 mA or less on average** during playback and ran for **at least seven hours**.

- Current was logged at the battery with USB disconnected.
- A separate run was timed from full charge to playback shutdown using the same playlist and volume.
- Cross-check: the 400 mAh pack at 45 mA gives a theoretical ceiling of about 8.9 h, which is consistent with the ≥ 7 h measured runtime after cutoff and capacity margins.

## Charging

The battery charged at **about 79 mA**, then the current tapered and the charger indicated completion.

- With the headphones off, current into the battery, battery voltage and charger status were logged through one charge cycle. The log shows the constant-current phase, the taper and the charge-complete indication.
- Cross-check: the charging and power PCB carried over from Rev 1 sets the MCP73833 fast-charge current with R4 = 12.7 kΩ, giving 1000 V / 12.7 kΩ ≈ 78.7 mA. This matches the measurement.
