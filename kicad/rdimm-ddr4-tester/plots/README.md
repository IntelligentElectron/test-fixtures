# Plots of `data-center-rdimm-ddr4-tester.kicad_pcb`

KiCad's own plots of the board in this fixture, made with kicad-cli 10.0.8 from the repository root. They are the reference a board reader's output is compared with.

```sh
kicad-cli pcb export gerbers --no-protel-ext --output kicad/rdimm-ddr4-tester/plots/ kicad/rdimm-ddr4-tester/data-center-rdimm-ddr4-tester.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-separate-th --output kicad/rdimm-ddr4-tester/plots/ kicad/rdimm-ddr4-tester/data-center-rdimm-ddr4-tester.kicad_pcb
```

Only the twelve copper films, the outline film and the drill files are kept. This board is here to prove copper at scale, and the smaller fixtures prove the other layers, so the mask, paste, silkscreen, fabrication, courtyard and user layer films, the job file and the position file were deleted after plotting: together they are 18 MB, 12.5 MB of it one user layer.

Zones are plotted as the board file stores them: `--check-zones` is not given, so nothing is refilled. Defaults apply to the options not given.

kicad-cli writes a `.kicad_prl` file beside the board when it runs; delete it rather than commit it.

The board sets some text in the font Lato, which the machine that made these plots does not have: kicad-cli drew that text in Verdana Bold. The films are no proof of how that text is drawn.
