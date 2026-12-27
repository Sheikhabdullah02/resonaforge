# Resonaforge: a patch antenna in HFSS and a Colpitts oscillator

Two radio circuits designed and simulated from first principles: a 2.5 GHz patch antenna in Ansys HFSS and a Colpitts oscillator in Multisim.

![The patch antenna model](figures/antenna-model.png)

## Patch antenna

| | Result |
|---|---|
| Resonance | 2.500 GHz |
| Reflection at resonance (S11) | -25.1 dB |
| Usable band | 2.469 to 2.530 GHz, or 2.44% |
| Realised gain | 8.15 dBi |

It resonates exactly where intended, and most of the power leaves the antenna. **The bandwidth misses its 3% target.** A thicker or lower-permittivity base would widen it.

![Reflection against frequency](figures/s11.png)

## Colpitts oscillator

![The oscillator circuit](figures/oscillator-circuit.png)

Doubling one capacitor lowers the frequency almost exactly as the theory predicts:

| C1 | Theory | Simulation | Output |
|---|---|---|---|
| 220 nF | 26.42 kHz | 26.46 kHz | 2.39 V peak to peak |
| 440 nF | 22.88 kHz | 22.94 kHz | 3.58 V peak to peak |

## Files

| Path | Contents |
|---|---|
| `patch-antenna-2p5ghz.aedt` | Antenna model for Ansys Electronics Desktop 2025 R2 |
| `figures/` | Circuits, waveforms and radiation patterns |

## Open it

Open `patch-antenna-2p5ghz.aedt` in Ansys Electronics Desktop 2025 R2 or later, then run **Analyze All** to simulate it. The Multisim file for the oscillator is not included, so its circuit and waveforms are pictures only.

## Limits

- These are simulations. Neither design has been built or measured.
- The antenna misses its bandwidth target.
