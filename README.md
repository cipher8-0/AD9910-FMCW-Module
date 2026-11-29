# RaptorWatch: AD9910 FMCW Waveform Module

Hardware design, STM32 firmware and Python control tools for an AD9910 DDS waveform generation module developed by **Otsile Diale** for the University of Cape Town final-year project (EEE4022S).

The AD9910 board generates single tones and linear chirps for an FMCW radar transmit chain. An external STM32L476 processing board configures the DDS over SPI, receives commands over USB CDC and supplies hardware-timed chirp triggers.

## Repository contents

| Folder | Contents |
| --- | --- |
| [hardware](hardware/) | KiCad project, PCB layout and hierarchical schematics for the DDS/RF module |
| [hardware/manufacturing](hardware/manufacturing/) | Existing Gerber, drill, BOM and component placement exports |
| [software](software/) | STM32CubeIDE firmware project, Python GUI, USB test scripts and detailed software documentation |
| [docs](docs/) | Repository migration and verification notes |

## Hardware

Open [DLXOTS001_FMCW_Module.kicad_pro](hardware/DLXOTS001_FMCW_Module.kicad_pro) in KiCad. The supplied files declare KiCad **10.0** as their generator version; use a compatible version.

The main schematic references `DDS_chip.kicad_sch` and `Power.kicad_sch`. Keep these sheets alongside the project. The PCB contains four copper layers. Its 3D models reference the standard `KICAD10_3DMODEL_DIR` libraries, which are installed separately with KiCad.

Manufacturing files are copied from the original project's `jlcpcb` folder. They are existing exports and have **not** been regenerated or checked for agreement with the current PCB. Regenerate and review the manufacturing outputs from the intended board revision before ordering.

The hardware here is the DDS/RF module. The external STM32 processing board's design files are not included.

## Firmware and PC tools

1. Import `software/Processing_board_testing` into STM32CubeIDE using **File > Import > General > Existing Projects into Workspace**.
2. Review `Core/Inc/dds_board.h` for the board pin mapping, reference clock and dry-run options.
3. Build, flash and connect the processing board over USB.
4. From the repository root, install the PC dependency and run the GUI:

```powershell
python -m pip install -r software/requirements.txt
python software/board_gui.py
```

To run the board-dependent checks, substitute the board's actual serial port:

```powershell
python software/test_usb.py COM5
python software/test_dds.py COM5
```

See the [software README](software/README.md) for the wiring, command reference and firmware details, and the [command layer explainer](software/DDS_COMMAND_LAYER_EXPLAINER.md) for implementation guidance.

## Credits and licensing

The STM32L476 processing board platform is by **Justin Pead**. STMicroelectronics and other third-party code retains its existing licence notices in the firmware tree. No new licence has been selected for the project's original hardware or software in this reorganisation.

## References

- [Analog Devices AD9910 product page and datasheet](https://www.analog.com/en/products/ad9910.html)
- [AD9910 evaluation board documentation](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad9910.html)
- [KiCad documentation](https://docs.kicad.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [pySerial documentation](https://pyserial.readthedocs.io/en/latest/)
- [Git documentation](https://git-scm.com/docs)
