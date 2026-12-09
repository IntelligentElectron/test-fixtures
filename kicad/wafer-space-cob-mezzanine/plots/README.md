# Plots of `1x1-mezzanine.kicad_pcb`

KiCad's own plots of the board in this fixture, made with kicad-cli 10.0.8 from the repository root. They are the reference a board reader's output is compared with.

```sh
kicad-cli pcb export gerbers --no-protel-ext --output kicad/wafer-space-cob-mezzanine/plots/ kicad/wafer-space-cob-mezzanine/1x1-mezzanine.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-separate-th --output kicad/wafer-space-cob-mezzanine/plots/ kicad/wafer-space-cob-mezzanine/1x1-mezzanine.kicad_pcb
kicad-cli pcb export pos --format csv --units mm --side both --output kicad/wafer-space-cob-mezzanine/plots/1x1-mezzanine-pos.csv kicad/wafer-space-cob-mezzanine/1x1-mezzanine.kicad_pcb
```

Every enabled layer is plotted. Zones are plotted as the board file stores them: `--check-zones` is not given, so nothing is refilled. Defaults apply to the options not given.

kicad-cli writes a `.kicad_prl` file beside the board when it runs; delete it rather than commit it.

The board sets some text in the font Audiowide, which the machine that made these plots does not have: kicad-cli drew that text in Verdana Regular. The films are no proof of how that text is drawn.
