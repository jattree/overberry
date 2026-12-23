# What runs on OverBerry

| | Tried | Start | List |
|---|---|---|---|
| **WHDLoad packages** | 4,007 | **3,960 (98.8%)** | [Every package](COMPATIBILITY-WHDLOAD.md) |
| **Floppy titles** | 4,354 | **4,146 (95.2%)** | [Every title](COMPATIBILITY-FLOPPIES.md) |

We start each one in OverBerry's emulator on a computer, set up as the A1200 would be, press its buttons, and check that it gets to its picture. It is a
test of what starts, not of whole games played to the end.

About 100 of the floppies that do not start need Workbench first ([issue 18](https://github.com/jattree/overberry/issues/18)).

## Timed on a real THE A1200

Copies from a USB stick, played on the TV with sound. 100% is the speed of a real Amiga. "Work for each picture" is how long the A1200 needs for one, and how
long it has: the difference is what it has to spare.

| Game | Copy | Speed in play | Work for each picture | Sound | Build | Date |
|---|---|---|---|---|---|---|
| Banshee | WHDLoad v4.0 AGA | 100% | 13.7 of 20 ms | Clean | 63 | 2026-12-23 |
| Reshoot Proxima 3 | Saved state from THE A1200 | 73% | 26.5 of 20 ms | 212 short gaps in 12 s | 63 | 2026-12-23 |
| Shadow Fighter | WHDLoad v1.0 AGA | 100% |  | 7 to 10 short gaps in 78 s | 62 | 2026-12-23 |

This table is growing: more games are being timed on the current build.

## Builds

| Build | Date | Amiberry | Update file's SHA-256 starts with |
|---|---|---|---|
| 62 | 2026-12-23 | 8.6.0 | `d17e40c2d3a1fda4` |
| 63 | 2026-12-23 | 8.6.0 | `d959693b077b0208` |

All are version 0.8-dev, with the processor at 1320 MHz. The two lists were made with development builds that had no number, so they give the date.

## Known problems

Games that are slow or misbehave have an issue each: [speed](https://github.com/jattree/overberry/labels/performance),
[compatibility](https://github.com/jattree/overberry/labels/compatibility).
