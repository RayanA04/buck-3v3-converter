# 3.3V Buck Converter

A small 2-layer board that turns 5 to 24 V into 3.3 V at up to 2 A, built around the Diodes AP63203 synchronous buck regulator. It works as a standalone power module and as the power stage reference for my STM32F405 flight controller.

**Board page (3D model, schematic, layers):** https://rayana04.github.io/Website/pcbs/board.html?id=buck-3v3-converter

![Top render](docs/images/render-top.png)

## Spec
| Item | Value |
|---|---|
| Input | 5 to 24 V (USB 5 V, 12 V adapters, 2S to 6S LiPo) |
| Output | 3.3 V, 2 A max |
| Regulator | AP63203WU (fixed 3.3 V, 1.1 MHz, TSOT-23-6) |
| Protection | SS54 Schottky for reverse polarity |
| Indicator | Green 3.3 V power LED |
| Connectors | Input: 5.08 mm screw terminal. Output: 1x3 2.54 mm header (3V3, GND, GND) |
| Board | 2-layer, 1.6 mm, 24.7 x 23.2 mm |
| Tool | KiCad 10 |

## Why a buck and not an LDO
At 24 V in and 2 A out, a linear regulator would burn (24 - 3.3) x 2 = 41 W as heat. A buck switches the input on and off and smooths it with an inductor, so it runs at roughly 90% efficiency across the whole input range.

## Design decisions
- **AP63203 (fixed 3.3 V).** The output voltage is set inside the chip, so there's no feedback divider to get wrong. FB still connects straight to the output so the chip can sense it.
- **Inductor: 3.9 uH, SWPA4030S3R9MT.** Worst-case ripple at 24 V in is about 0.66 A (33% of 2 A), so peak current is about 2.33 A. This part's 3 A saturation rating covers that with margin.
- **Input caps.** 10 uF 50 V (1206) plus 100 nF 50 V right at the VIN pin. 50 V parts because ceramics lose a lot of capacitance under DC bias. A 47 uF 35 V electrolytic damps the voltage spike from hot-plugging a LiPo on long leads.
- **Output caps.** 2 x 22 uF 25 V (0805), per the datasheet's 3.3 V design.
- **Bootstrap cap.** 100 nF between BST and SW powers the high-side gate driver.
- **Reverse polarity.** An SS54 Schottky in series. It costs about 0.6 W at 5 V in and full load, but it's one part and can't be wired wrong. A P-FET would waste less, but at 24 V it needs a zener to protect its gate.
- **EN tied to VIN**, so the regulator starts as soon as power is applied.

## Layout
- **Hot loop first.** The input caps sit right against U1's VIN and GND pins, with a direct GND trace from pin 4 to the input cap. That keeps the high di/dt loop tiny, so it doesn't radiate noise.
- **Short switch node.** The SW trace from U1 to the inductor is short and 1 mm wide. It's the noisiest net on the board.
- **Power traces 1 mm** (VIN, +3V3, SW, GND, input diode path), narrowing to 0.5 mm only where they enter U1's 0.95 mm-pitch pins. FB is a thin 0.2 mm sense trace.
- **GND pours on both layers**, stitched with vias, giving the switching current a short return path and spreading U1's heat.
- ERC 0 errors. DRC 0 errors, 0 warnings, 0 unconnected.

## Rev 2 ideas
- Move the output caps right next to the inductor's output pad to cut output ripple.
- Swap the Schottky for a P-FET reverse protection to save the 0.6 W diode loss.
- Add a test point on the switch node and the output for scope measurements.

## Files
- `hardware/` KiCad project (schematic, PCB, project library)
- `fab/` Gerbers, drill files, BOM and pick-and-place for JLCPCB
- `docs/images/` renders
