# Drill Studio — download

Drill Studio makes drilling G-code (`.nc`) for a CNC router with a RichAuto controller: enter the blank size and the hole layout, check the table view, save the file to a USB drive and run it on the machine. English and Russian interface.

![Drill Studio](screenshot.png)

## Download

**[⬇ DrillStudio_0.1_Windows.zip](https://github.com/YakushenkoAndrey/drill-studio-download/releases/latest/download/DrillStudio_0.1_Windows.zip)** (46 MB, Windows 10/11, 64-bit)

or open **[Releases](https://github.com/YakushenkoAndrey/drill-studio-download/releases/latest)** and click the zip under *Assets*.

## Start

1. Unzip the archive into any folder (don't run it from inside the zip).
2. Run `DrillStudio.exe`. Nothing to install.
3. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (the program isn't digitally signed).

## First steps

- Switch the language at the top right: **EN | RU**.
- **Open job…** → `example_5x5.drilljob` (5 blanks, 145 × 1800 × 13 mm, 5 holes each).
- Change the sizes on the left — the table view, the checks and the G-code update instantly.
- **Save to USB drive** writes the `.nc` file for the controller.

## On the machine

XY zero at the bottom-left corner of blank #1, Z zero on top of the material. For the first run, do a dry run in the air (Z0 30 mm above the material) with a hand on STOP, and check the machine calibration (X, Y, Z) before real drilling.

The G-code uses only `G0`/`G1` and `M3`/`M5`/`M30` — no `G81`/`G83` cycles, no tool changes.
