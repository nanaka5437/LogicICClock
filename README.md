# LogicICClock

KiCad 10 project for a logic-IC clock PCB.

## Open the project

Open `LogicICClock.kicad_pro` with KiCad 10. The project includes a hierarchical schematic sheet, `2.kicad_sch`, and the project-local `CDLogic` symbol library declared in `sym-lib-table`.

## Repository layout

- `LogicICClock.kicad_pro`, `.kicad_sch`, `.kicad_pcb` — primary KiCad project files
- `2.kicad_sch` — hierarchical schematic sheet
- `libraries/symbols/` — project-local KiCad symbol libraries
- `manufacturing/jlcpcb/gerber/` — Gerber and drill fabrication files
- `manufacturing/jlcpcb/production_files/` — BOM, CPL, and packaged Gerbers for JLCPCB
- `local/` — local-only backups and analysis output; excluded from Git

## Verification

The PCB has been checked with KiCad 10 DRC with zero violations and zero unconnected items.

## License

No license has been selected yet. Add a `LICENSE` file before publishing if you intend to grant reuse rights.
