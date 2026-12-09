# test-fixtures

Public, curated, **redistributable** EDA design fixtures shared across IntelligentElectron
tooling. Consumed by **universal-netlist** and **pcb-lens** (as a git submodule at
`test/fixtures`) for CI tests. See `README.md`; attribution in `NOTICE.md`.

## Structure
- `kicad-boards/` — KiCad boards with no schematic, for the board reader: a `.kicad_pcb` with its project file
  and custom rules file (`.kicad_dru`), and in `plots/` the design rule check report of `kicad-cli` and the net class
  KiCad resolves each net to. The two here are boards whose report cites custom rules by name.
- `kicad/` — 19 KiCad projects, deliberately diverse for **KiCad parser development**:
  flat → deep hierarchy (up to 24 sheets, depth 5), buses, global/hierarchical labels,
  power symbols, varied domains. Exactly one single-sheet design among the schematic fixtures
  (no-hierarchy baseline). Six small projects cover board formats: KiCad 4
  (`sensact-inpext-kicad4`), KiCad 5 (`ir-thermometer-kicad5`, unrouted, and `ingame-hid-kicad5`,
  routed with stored zone fill) a KiCad 10 `padstack`
  (`wafer-space-cob-mezzanine`), a hatched zone and a micro via (`usb-switch-hatch-microvia`), and
  Bezier curves, a text box, an image, a barcode and knockout text (`kicad-make-test-project`).
- `altium/` — Altium `.PrjPcb`/`.SchDoc` designs.
- `cadence/` — Cadence Allegro/CIS designs (+ exported `.dat`).
- `odbpp/` — ODB++ jobs, one folder per design and exporter, each kept in its published form
  (dir, zip, tgz) beside its native board where upstream has one. `odbpp/README.md` lists them;
  the two `kicad-*` jobs are `kicad-cli pcb export odb` output with the command in their README.
- `ipc2581/` — IPC-2581 PCB layout boards (RevA/B/C), **downloaded on demand** via
  `ipc2581/download-fixtures.sh`; large XML is gitignored, only script + README tracked.
- `NOTICE.md` — upstream, license, copyright per fixture.

## Rules for changes
- **Public repo — keep it that way.** Other repos' CI clone it.
- **Only redistributable fixtures** (permissive / OSHW licenses). Add every new fixture to
  `NOTICE.md` (upstream URL + license + copyright). No unlicensed / all-rights-reserved files.
- **Keep it small and curated.**
- Prune 3D models and production outputs a test does not read from KiCad fixtures.
- A KiCad board fixture keeps KiCad's own plots of its board in `plots/` (Gerber, drill and position
  files from `kicad-cli`, with the commands and the KiCad version in `plots/README.md`): they are the
  reference a board reader is compared with. Beside them are KiCad's design rule check report of the
  board and the net class KiCad resolves each net to, the reference for a reader's rules, with the run
  date removed from the report. Films the upstream project published are kept in
  `upstream-gerbers/` only where they draw the same board as the fixture's file.
- universal-netlist/pcb-lens pull this via submodule; after changing fixtures, those repos'
  submodule pointers must be bumped (`git submodule update --remote`) to pick up the change.

## Consumed by (submodule)
```sh
git submodule add https://github.com/IntelligentElectron/test-fixtures test/fixtures
# CI: actions/checkout with submodules: true  (public repo -> default token is enough)
```
