# What runs, and on which build

Results from a real THE A1200 running OverBerry, each with the build it was measured on. A later build can be
faster. More results are added as we measure them.

## Builds

| Build | Date | Amiberry | Update file's SHA-256 starts with |
|---|---|---|---|
| 62 | 2026-12-23 | 8.6.0 | `d17e40c2d3a1fda4` |
| 63 | 2026-12-23 | 8.6.0 | `d959693b077b0208` |

All of them are version 0.8-dev, with the processor at 1320 MHz.

## The bundled games

The games that come with THE A1200, copied from our own unit. Each ran on the TV with sound for 42 seconds, with fire pressed every three seconds. The figures
are from the last 12 seconds.

- **Speed:** 100% is the speed of a real Amiga.
- **Work for each picture:** how long the A1200 needs, and how long it has. The gap between them is what it has to spare.

| Game | Speed | Work for each picture | Sound | Build | Date |
|---|---|---|---|---|---|
| Alien Breed - Tower Assault | 100% | 14.7 of 20 ms | Clean | 63 | 2026-12-23 |
| Beneath a Steel Sky | 100% | 12.2 of 20 ms | Clean | 63 | 2026-12-23 |
| Defender of the Crown | 100% | 12.4 of 20 ms | Clean | 63 | 2026-12-23 |
| Defender of the Crown II | 100% | 13.0 of 20 ms | Clean | 63 | 2026-12-23 |
| It Came from the Desert | 100% | 9.7 of 20 ms | Clean | 63 | 2026-12-23 |
| It Came from the Desert II - Antheads | 100% | 9.8 of 20 ms | Clean | 63 | 2026-12-23 |
| Lords of the Rising Sun | 100% | 13.0 of 20 ms | Clean | 63 | 2026-12-23 |
| Lure of the Temptress | 100% | 9.4 of 20 ms | Clean | 63 | 2026-12-23 |

## Played by hand

| Title | Kind | Speed in play | Sound | Build | Date |
|---|---|---|---|---|---|
| Shadow Fighter | WHDLoad | 100% | 7 to 10 short sound gaps in 78 seconds | 62 | 2026-12-23 |

## Known problems

Titles that are slow or misbehave have an issue each: [the list](https://github.com/jattree/overberry/issues?q=is%3Aissue+label%3Aperformance%2Ccompatibility).

## Tell us about a game

OverBerry is not out yet. Once you have it, [open an issue](https://github.com/jattree/overberry/issues/new) with the game's name and version, the kind of file (floppy, WHDLoad, CD32), the build, and
what you saw. Please do not attach games or Kickstarts.
