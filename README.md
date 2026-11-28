# Drill Studio — download

Drill Studio makes G-code (`.nc`) for a CNC router with a RichAuto controller. Two modes:

- **Drilling** — holes in panel blanks: enter the blank size and the hole layout. **Zero X0 Y0 in the middle of the row** (or its center) — an error in the blank width builds up from the middle both ways and is half as big at the outer blanks.
- **Cutting** — rectangular parts cut out of a sheet along the contour: sheet, cutter diameter, a table of parts (mm or inches), passes and tabs. **Nesting** packs the parts tightly on the sheet, rotated by 90° where allowed; sheet size presets; the machine table size (1300 × 2500 by default) is checked in both modes. **Layout direction** — along the sheet length (a whole offcut strip stays on the right) or across the width (offcut at the top); the offcut size is shown.

Check the top view, *new in 0.6:* **simulate** the job on it (play / pause, rewind, speed ×0.5 … ×500 — the tool moves along the G-code, drilled holes and cut contours turn red), save the file to a USB drive and run it on the machine. English and Russian interface.

![Drill Studio — Drilling](screenshot.png)

![Drill Studio — Cutting](screenshot_cutting.png)

![Drill Studio — Simulation](screenshot_simulation.png)

## Download

**[⬇ DrillStudio_0.6_Windows.zip](https://github.com/YakushenkoAndrey/drill-studio-download/releases/latest/download/DrillStudio_0.6_Windows.zip)** (46 MB, Windows 10/11, 64-bit)

or open **[Releases](https://github.com/YakushenkoAndrey/drill-studio-download/releases/latest)** and click the zip under *Assets*.

## Start

1. Unzip the archive into any folder (don't run it from inside the zip).
2. Run `DrillStudio.exe`. Nothing to install.
3. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (the program isn't digitally signed).

## First steps

- Switch the language at the top: **EN | RU**; switch the mode with the **Drilling | Cutting** tabs.
- **Open job…** → `example_5x5.drilljob` (Drilling: 5 blanks, 145 × 1800 × 13 mm, 5 holes each)
  or `example_mdf_strips.cutjob` (Cutting: 4 strips 1.5″ × 12″ from 16 mm MDF, 1/4″ cutter)
  or `example_nesting.cutjob` (Cutting: 32 parts of 4 sizes nested on one sheet)
  or `example_6_blanks_zero_mid.drilljob` (Drilling: 6 blanks 146.7 mm, zero on the joint of #3 and #4). The tab switches by itself.
- Change the sizes on the left — the view, the checks and the G-code update instantly.
- **Save to USB drive** writes the `.nc` file for the controller.

## On the machine

- **Drilling:** XY zero at the bottom-left corner of blank #1 (or in the middle / center of the row — the instruction under the view says where), Z zero on top of the material.
- **Cutting:** XY zero at the bottom-left corner of the sheet, Z zero on top of the sheet. The controller may ignore the feed in the file — set **Work Speed** on its start screen to the cutting feed. Cut the tabs with a knife after the job.
- For the first run of any file, do a dry run in the air (Z0 30 mm above the material) with a hand on STOP, and check the machine calibration (X, Y, Z) before real work.

The G-code uses only `G0`/`G1` and `M3`/`M5`/`M30` — no `G81`/`G83` cycles, no tool changes.
