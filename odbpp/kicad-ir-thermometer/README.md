# kicad-ir-thermometer

ODB++ job exported from the KiCad fixture board `kicad/ir-thermometer-kicad5/IR_Thermometer.kicad_pcb` with KiCad 10.0.8, from the repository root:

```sh
kicad-cli pcb export odb --compression tgz --output odbpp/kicad-ir-thermometer/IR_Thermometer-odb.tgz kicad/ir-thermometer-kicad5/IR_Thermometer.kicad_pcb
```

Defaults apply to the options not given: `--units mm`, `--precision 2`. The native board is the KiCad fixture above; it is not copied here. License and attribution follow that fixture (see `NOTICE.md`).

kicad-cli writes a `.kicad_prl` file beside the board when it runs; delete it rather than commit it.
