# 3.3V Buck Converter

A small 2-layer board that turns 5-24 V into 3.3 V at up to 2 A, built around the Diodes AP63203 synchronous buck regulator. It also serves as the power stage reference for the STM32F405 flight controller.

## Spec
| Item | Target |
|---|---|
| Input | 5-24 V (USB 5 V, 12 V adapters, 2S-6S LiPo) |
| Output | 3.3 V, 2 A max |
| Regulator | AP63203WU (fixed 3.3 V, 1.1 MHz, TSOT-26) |
| Protection | Reverse polarity on input |
| Indicator | 3.3 V power LED |
| Connectors | Input: 2-pin (screw terminal or JST-XH). Output: 2.54 mm header (3V3, GND) |
| Board | 2-layer, 1.6 mm, as small as it can sensibly be |

## Layout
- `hardware/` KiCad project
- `fab/` Gerbers and drill files
- `docs/images/` renders
