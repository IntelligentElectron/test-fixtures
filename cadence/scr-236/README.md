# SCR-236

An OrCAD Capture schematic of a controller board (11 pages, 388 nets) from a
PCB design course.

- Upstream: <https://github.com/janghe11/Allegro_OrCAD_PCB_Design>, path
  `1004/`, commit `de307c73423c614ec1e336f518ebbd65b95b6780`
- License: no license file upstream; removed if its author asks
- `SCR-236.dsn` is unmodified
  (SHA-256 `73539a6a3b261b094d5f8e750011c9a732f2341cfc8267dcff20b160cd205fd0`)

## What it exercises

`U9` and `U11` are 74HC14 hex inverters. Each draws its supply pins 14 and 7 on
several sections, wires them on one (`IN_VCC` and `GND_PT_IN`), and leaves them
unwired on the others. The same physical pin is on a net in one place and
unconnected in another.

universal-netlist answers queries with the wired net (`U9.14` on `IN_VCC`) and
refuses to export the design, naming `U9.14`, `U9.7`, `U11.14` and `U11.7` as
on a net and also left unconnected.
