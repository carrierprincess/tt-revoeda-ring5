## How it works

A NAND gate and four CMOS inverters in a loop, built from SKY130 1.8 V transistors (NMOS
0.68/0.15 µm, PMOS 1.36/0.15 µm). One input of the NAND gate is the loop and the other is
the enable on `ui[0]`. With the enable high the loop has an odd number of inversions and no
stable state, so it oscillates; with the enable low the NAND output is held high and the
loop stops. A fifth inverter outside the loop buffers the output to `ua[0]`, so the pad's
capacitance does not load the oscillator.

The oscillator was drawn and compared with its schematic, and the tile was checked against
the design rules and written out as this project, in [RevoEDA](https://github.com/carrierprincess/revolution-eda).
It is a test of that flow, not a useful circuit: the ring runs far faster than the analog pad
can pass, so only a reduced swing is expected at the pin.

## How to test

Power the design, drive `ui[0]` high and look at `ua[0]` with an oscilloscope. Drive `ui[0]`
low and the output should settle to a steady level.

## External hardware

An oscilloscope.
