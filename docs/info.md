## How it works

Five CMOS inverters in a loop, built from SKY130 1.8 V transistors (NMOS 0.68/0.15 µm,
PMOS 1.36/0.15 µm). An odd number of inversions has no stable state, so the loop oscillates.
The output of the last inverter is wired to `ua[0]`.

The oscillator was drawn and compared with its schematic, and the tile was checked against
the design rules and written out as this project, in [RevoEDA](https://github.com/carrierprincess/revolution-eda).
It is a test of that flow, not a useful circuit: the output node drives the analog pad
directly, with no buffer, so the pad's capacitance sets the frequency.

## How to test

Power the design and look at `ua[0]` with an oscilloscope. Expect a slow, rounded waveform
between ground and 1.8 V.

## External hardware

An oscilloscope.
