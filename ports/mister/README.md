# MiSTer

The port's code runs on the MiSTer's ARM, with an FPGA core
([Pinedra GPU SPEC VR2](https://github.com/pinedra-collection/pinedra-gpu-spec-vr2)) in place of the Dreamcast's graphics chip.

| Project | By | Ported from | Where |
|---|---|---|---|
| [Crazy Taxi (Dreamcast)](https://gitlab.com/catallo/crazy-taxi-dreamcast-port) | catallo | [Crazy Taxi](https://github.com/consolesplayingconsoles/crazy-taxi-decomp) | `port/runtime/pnd_*.c`, `port/arm/` |
| [Crazy Taxi (NAOMI)](https://gitlab.com/catallo/crazy-taxi-naomi-port) | catallo | itself, from [Crazy Taxi](https://github.com/consolesplayingconsoles/crazy-taxi-decomp) | `port/runtime/`, `port/arm/` |

More ports are welcome: add yours, or one you know of, to the table.
