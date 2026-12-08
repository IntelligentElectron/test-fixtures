# ODB++ fixtures

ODB++ jobs for the ODB++ board reader, one folder per design. Each job is kept in the form its upstream published it (directory, `.zip` or `.tgz`), and the native board of the same design sits beside it where the upstream repository commits one. Attribution and licenses are in `../NOTICE.md`; each folder carries its upstream license file.

The exporter and version come from each job's `misc/info` (`ODB_SOURCE`, `ODB_VERSION_MAJOR`, `ODB_VERSION_MINOR`).

| Folder | Exporter (`ODB_SOURCE`) | Version | Job and form | Native board | What it adds |
|--------|-------------------------|---------|--------------|--------------|--------------|
| allegro-parallella-meta-carrier | Cadence Allegro extract file (saved by ODB++ Viewer 9.4) | 7.0 | `meta_carrier_odb_rev1.zip` | `meta_carrier_lay_rev1.brd`; schematic in `cadence/parallella-meta-carrier` | Allegro v7, step `stp`, no `UNITS` in `misc/info` |
| allegro-pc069c | Cadence Allegro extract file (Allegro 2409) | 8.1 | `pc069c_toplevel_25.tgz` | `pc069c_toplevel_25.brd` | Allegro v8.1 |
| altium-infinity-esc | Altium Designer (older export, no `misc/info`) | none stated | `odb/` directory, `odb.zip`, `ESC.tgz` | `ESC.PcbDoc` with `Infinity.PrjPcb` and its six sheets, and the Gerber films of that board in `Gerber/` | Two negative plane layers; the same board published in all three forms (the `.zip` holds 84 files, the directory and `.tgz` 51) |
| altium-nfc-wisp | Altium Designer (older export, no `misc/info`) | none stated | `odb/` directory | `nfc-epd.PcbDoc`, and its Gerber films in `Gerber Files/` | One negative plane layer with thermal reliefs (`thr` symbols); board, ODB++ job and Gerber films of one state of the design |
| altium-amds-daisy-chain | Altium Designer 24.9 | 8.1 | `odb/` directory | `pcb-daisy-chain.PcbDoc` with `daisy-chain.PrjPcb` and its two sheets | Current Altium export, 4 layers |
| diptrace-drv2667 | DipTrace 3.0 | 7.8 | `drv2667/` directory | `DRV2667.dip`, and its ASCII form `DRV2667.asc` | 42 members stored `.Z`-compressed; CRLF line ends; `.sum` checksum files |
| fusion-koshiro-esc | Autodesk Fusion Electronics | 8.1 | `esc_v311.zip` | none committed upstream | Fusion export |
| xpedition-hw-0004-nixie | Xpedition Layout XENTP2504 | 8.0 | `HW-0004_B.tgz` | none committed upstream | Xpedition export, step `board2`, `UNITS=INCH` |
| flux-derek-cluster-controller | flux.ai | 8.1 | `derek-cluster-controller-v2.zip` | native `.flx` (10.7 MB) left upstream; its IPC-D-356 netlist `*.d356` is kept as a reference | flux.ai export |
| kicad-ir-thermometer | KiCad EDA 10.0.8 | 8.1 | `IR_Thermometer-odb.tgz` | `kicad/ir-thermometer-kicad5` | Exported here; command in its README |
| kicad-wafer-space-cob-mezzanine | KiCad EDA 10.0.8 | 8.1 | `1x1-mezzanine-odb.zip` | `kicad/wafer-space-cob-mezzanine` | Exported here; command in its README |

The job in `altium-infinity-esc` is of another state of the board than the `.PcbDoc` and the Gerber films beside it (608 drilled vias against 626); the films match the `.PcbDoc`.

No fixture yet has a panel step (step-and-repeat), and none comes from PADS, Zuken, Eagle or EasyEDA: the public jobs found for those cases carry no license that permits redistribution.
