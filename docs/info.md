## How it works

A NAND gate and four CMOS inverters in a loop, built from SKY130 1.8 V transistors (NMOS
0.68/0.15 µm, PMOS 1.36/0.15 µm). One input of the NAND gate is the loop and the other is
the enable on `ui[0]`. With the enable high the loop has an odd number of inversions and no
stable state, so it oscillates; with the enable low the NAND output is held high and the
loop stops.

The loop also clocks a chain of ten flip-flops from the SKY130 high-density standard cell
library (`sky130_fd_sc_hd__dfxbp_1`), each wired to divide by two. The chain's output, the
ring frequency divided by 1024, is buffered to `uo[0]`. In simulation the ring period is
about 0.3 ns at the typical corner, which puts `uo[0]` near 3 MHz.

A fifth inverter outside the loop drives `ua[0]`. It is too small to move the analog pad at
the ring's speed, so only a small swing is expected there; `uo[0]` is the output to measure.

The oscillator was drawn by hand. The divider was placed in rows and routed from its
schematic by the tool. Both were compared with their schematics, and the tile was checked
against the design rules and written out as this project, in
[RevoEDA](https://github.com/carrierprincess/revolution-eda). It is a test of that flow.

## How to test

Power the design and drive `ui[0]` high. Measure the frequency on `uo[0]`: it is the ring
frequency divided by 1024. Drive `ui[0]` low and `uo[0]` should stop toggling.

## External hardware

A frequency counter or an oscilloscope.
