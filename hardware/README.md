# DDS/RF hardware

Open `DLXOTS001_FMCW_Module.kicad_pro` with a KiCad version compatible with the files' 10.0 generator version.

| File | Purpose |
| --- | --- |
| `DLXOTS001_FMCW_Module.kicad_pro` | Project settings |
| `DLXOTS001_FMCW_Module.kicad_sch` | Main schematic |
| `DDS_chip.kicad_sch` | DDS schematic sheet |
| `Power.kicad_sch` | Power schematic sheet |
| `DLXOTS001_FMCW_Module.kicad_pcb` | PCB layout |
| `manufacturing/gerber/` | Existing Gerber and drill files, with drill maps |
| `manufacturing/production_files/` | Existing BOM, component placement CSV and Gerber ZIP |

The schematic symbols and board footprints used in the saved design are embedded in the KiCad source files. No separate custom library folders or library tables were present in the supplied hardware folder. Editing or updating symbols/footprints may require the corresponding libraries. Standard 3D model files are referenced through `KICAD10_3DMODEL_DIR` and are not bundled.

Backups, personal KiCad settings (`.kicad_prl`) and the JLCPCB plugin's local `project.db` were omitted. Manufacturing exports were preserved byte-for-byte; their correspondence to the latest design has not been verified. No ERC, DRC or fabrication validation was performed during repository preparation.

Reference: [KiCad documentation](https://docs.kicad.org/).
