# labComm projecton

A small OrCAD Capture schematic (one page, 31 nets) from a student lab project.

- Upstream: <https://github.com/kiki30501/Orcad-Projects>, path
  `labComm_projecton/`, commit `d4f40e4d5865095e7cc6873539e0287de71919bb`
- License: no license file upstream; removed if its author asks
- `LABCOMM_PROJECTON.DSN` is unmodified
  (SHA-256 `51cdbf73e8cc3d0ce99ed2c0abfa4ace995151d8e900f2bbf90be3dceb6959dc`)

## What it exercises

`U10` is an LM324 drawn as several sections, and each section draws the
package's supply pins 4 and 11. One section wires pin 4 to `+10V` and pin 11 to
`-10V`; another wires them to the unnamed nets `N5769` and `N5793`. The
schematic puts one physical pin on two nets.

A reader lists `U10.4` under both `+10V` and `N5769`, and `U10.11` under both
`-10V` and `N5793`. A netlist format that gives each pin one net cannot hold
that, so universal-netlist answers queries on the design and refuses to export
it, naming the two pins and their nets.
