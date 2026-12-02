# SoftJaw Gridfinity

Gridfinity boxes for machine-shop tooling, drawn and printed at [SoftJaw Design](https://www.softjawdesign.com) in
Houston. They fit the standard 42 mm [Gridfinity](https://gridfinity.xyz) grid by Zack Freedman.

![Printed collet trays in a tool drawer](images/collet-drawer.jpg)

## ER collet trays

A tray is a **holder** (a Gridfinity box with one open pocket) and loose **inserts**, one per collet. Each insert
has a tapered seat for its collet and a recess for a size label. Lift an insert out to carry the collet to the
machine; the label goes with it.

| Collet | Holder | Grid | Inserts per holder | Insert |
| --- | --- | --- | --- | --- |
| ER11 | `214-00154-01C` | 2 x 2.5 | 20 | `214-00155-01B` |
| ER16 | `214-00154-05A` | 2.5 x 2.5 | 12 | `214-00155-05A` |
| ER20 | `214-00154-02C` | 2.5 x 2.5 | 12 | `214-00155-02B` |
| ER32 | `214-00154-03C` | 2 x 2.5 | 4 | `214-00155-03B` |
| ER40 | `214-00154-04C` | 2.5 x 2.5 | 4 | `214-00155-04B` |

The files are in [`er-collets/`](er-collets/). The ER11, ER20, ER32 and ER40 sets are printed and in daily use.
**The ER16 set is drawn to the same rules but has not been printed yet**: print one insert and try a collet in it
before printing a full set.

The feet are on a 21 mm half pitch, so a 2.5-unit tray can sit on a standard 42 mm baseplate.

![ER32 and ER40 trays](images/collet-trays-er32-er40.jpg)

### Files

For each part there are two files:

- `<part number> <name>.3mf`: the plain model, in millimeters, as exported from SolidWorks. Use this one for a
  single-color print or in any slicer.
- `<part number> <name> - painted.3mf`: a Bambu Studio project with the two colors already assigned: the body and the
  chamfers on filament 2 (tan), the top 4 mm on filament 4 (brown). Change the filament slots to the ones you have
  loaded.

The part number is set into the bottom of every part, so a tray can be printed again later from the number on it.

### Printing

- Printed on a Bambu Lab X1 Carbon, 0.4 mm nozzle, PLA Matte, textured PEI plate.
- Printed at 0.20 mm layers with 15 % infill, and at 0.28 mm layers with 10 % infill. The thicker layers take about a
  quarter less time.
- An insert drops into its holder with 0.015 in (0.4 mm) of clearance a side.
- One 256 mm plate takes two ER20 holders with all 24 of their inserts:

![Two ER20 sets on one plate](images/plate-two-er20-sets.png)

## License

Free for personal use: print these for yourself, at home or in your own shop. Selling the files or prints, or
sharing the files elsewhere, needs permission. The full terms are in [LICENSE.md](LICENSE.md).

Questions, or want a set printed for you? [softjawdesign.com](https://www.softjawdesign.com/quote/?process=fdm).
