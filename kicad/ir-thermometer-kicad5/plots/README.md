# Plots of `IR_Thermometer.kicad_pcb`

KiCad's own plots of the board in this fixture, made with kicad-cli 10.0.8 from the repository root. They are the reference a board reader's output is compared with.

```sh
kicad-cli pcb export gerbers --no-protel-ext --output kicad/ir-thermometer-kicad5/plots/ kicad/ir-thermometer-kicad5/IR_Thermometer.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-separate-th --output kicad/ir-thermometer-kicad5/plots/ kicad/ir-thermometer-kicad5/IR_Thermometer.kicad_pcb
kicad-cli pcb export pos --format csv --units mm --side both --output kicad/ir-thermometer-kicad5/plots/IR_Thermometer-pos.csv kicad/ir-thermometer-kicad5/IR_Thermometer.kicad_pcb
```

Every enabled layer is plotted. Zones are plotted as the board file stores them: `--check-zones` is not given, so nothing is refilled. Defaults apply to the options not given.

kicad-cli writes a `.kicad_prl` file beside the board when it runs; delete it rather than commit it.

This board was saved by a KiCad older than 6, and kicad-cli 10 reports that it converts such a board's zone fills on a best-effort basis. The zone copper on these films is therefore KiCad 10's conversion and is no proof of the fill polygons the file stores.
