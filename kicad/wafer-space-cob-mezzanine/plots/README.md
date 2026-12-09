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

## Rules

`1x1-mezzanine-drc.json` is KiCad's own design rule check of the board, and `1x1-mezzanine-netclasses.json` the net class KiCad resolves each net to. They are the reference a reader's rules are compared with: the report states the constraint behind each violation it finds, with its value.

```sh
kicad-cli pcb drc --format json --severity-all --all-track-errors --output kicad/wafer-space-cob-mezzanine/plots/1x1-mezzanine-drc.json kicad/wafer-space-cob-mezzanine/1x1-mezzanine.kicad_pcb
```

The net classes come from KiCad's Python (`pcbnew`, the interpreter KiCad ships), which loads the board with its project:

```python
import json, pcbnew
board = pcbnew.LoadBoard("kicad/wafer-space-cob-mezzanine/1x1-mezzanine.kicad_pcb")
nets = {str(name): net.GetNetClassName() for name, net in board.GetNetsByName().items() if str(name)}
json.dump({"kicad": pcbnew.GetBuildVersion(), "nets": nets}, open("kicad/wafer-space-cob-mezzanine/plots/1x1-mezzanine-netclasses.json", "w"), indent=1, sort_keys=True)
```

A net in several classes is named with all of them, joined by commas. Zones are checked as the board file stores them: nothing is refilled. The run date is removed from the report.
