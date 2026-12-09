# Rule references of `logix-core.kicad_pcb`

KiCad's own answers about the rules of the board in this fixture, made with KiCad 10.0.8 from the repository root. They are the reference a reader's rules are compared with. This fixture keeps no films.

`logix-core-drc.json` is KiCad's design rule check of the board. The report states the constraint behind each violation it finds, with its value, and names the custom rule of `logix-core.kicad_dru` a violation comes from.

```sh
kicad-cli pcb drc --format json --severity-all --all-track-errors --output kicad-boards/logix-core-custom-rules/plots/logix-core-drc.json kicad-boards/logix-core-custom-rules/logix-core.kicad_pcb
```

`logix-core-netclasses.json` is the net class KiCad resolves each net to, from KiCad's Python (`pcbnew`, the interpreter KiCad ships), which loads the board with its project:

```python
import json, pcbnew
board = pcbnew.LoadBoard("kicad-boards/logix-core-custom-rules/logix-core.kicad_pcb")
nets = {str(name): net.GetNetClassName() for name, net in board.GetNetsByName().items() if str(name)}
json.dump({"kicad": pcbnew.GetBuildVersion(), "nets": nets}, open("kicad-boards/logix-core-custom-rules/plots/logix-core-netclasses.json", "w"), indent=1, sort_keys=True)
```

A net in several classes is named with all of them, joined by commas. Zones are checked as the board file stores them: nothing is refilled. The run date is removed from the report.

kicad-cli writes a `.kicad_prl` file beside the board when it runs; delete it rather than commit it.
