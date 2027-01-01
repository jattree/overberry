# OverBerry developer manual

For people who write Amiga programs, make tools for a games collection, or want to know how OverBerry works. It goes with OverBerry 0.9.118.
For playing games, there is a [user manual](USER-MANUAL.md).

**Contents**

1. [What is in it](#what-is-in-it)
2. [Getting in: SSH](#getting-in-ssh)
3. [Debugging an Amiga program on the real machine](#debugging-an-amiga-program-on-the-real-machine)
4. [Getting your program onto the A1200](#getting-your-program-onto-the-a1200)
5. [How a game gets its Amiga](#how-a-game-gets-its-amiga)
6. [The list of WHDLoad games](#the-list-of-whdload-games)
7. [The catalogue](#the-catalogue)
8. [Guides](#guides)
9. [Saves](#saves)
10. [Controllers](#controllers)
11. [OverArch](#overarch)
12. [Updates](#updates)
13. [The source](#the-source)
14. [Reporting a fault](#reporting-a-fault)

---

## What is in it

OverBerry is a whole system for THE A1200, not a menu on top of somebody else's. There is no desktop, no X or Wayland, no RetroArch and no EmulationStation in it.

| Layer | What it is |
|---|---|
| Boot | U-Boot 2026.10 and Trusted Firmware-A 2.16, with our changes. Picks one of two systems, and goes back to the other if the new one fails |
| Linux | 7.4 (release candidate), 64-bit, with our changes for the board: the picture, the sound, the processor's clock |
| Emulator | Amiberry 8.6.0 as a 64-bit core, with more than 140 changes of our own, compiled with a profile of itself running games on this processor |
| Player | Runs the core and talks to the display directly. It has the pause menu, saves, rewind, CRT look, MIDI, serial, the guide reader and the frame timing. It is an ordinary user, not root |
| Fogjaw | The shelf: one program in C that draws straight to the display. It knows the games, their settings, the network, updates and everything in the menu |
| OverSpec | The Spectrum's and the Spectrum Next's players |
| OverArch | Our own player for libretro cores, each built for this processor |

The shelf and the player are never on the screen at the same time. The shelf lets go of the display, starts the player, and comes back when it ends. So while you play, a game has the machine to itself.

**How the frame is kept:** the emulator makes a frame, the player shows it at the TV's next picture, and the sound follows the TV's clock. The performance overlay in the pause menu shows what each frame cost.

## Getting in: SSH

SSH is off until you add a key. There is no password login.

1. Plug in a network adapter and join your network: Settings, Wi-Fi & Network.
2. Copy your **public** key to the stick as `OVERBERRY/bench.pub`. Nothing else in the file.
3. Choose System, Developer, SSH Keys, and add it. That turns SSH on. The line SSH Access turns it off again when you don't need it.
4. `ssh root@THE-ADDRESS`. Settings, Wi-Fi & Network shows the address.

The system runs from memory. What you change in `/data` and on the stick stays, and everything else is as it was at the next start. Your stick is at `/mnt`.

| Place | What is there |
|---|---|
| `/mnt` | Your stick |
| `/data/profile/0` | Settings and favourites |
| `/data/saves` | Saves. With a stick in, this is the file `OVERBERRY/Saves.img` |
| `/tmp/carousel.log` | What the shelf and the game said since the start |
| `/usr/share/licenses` | The licences of everything in it |

## Debugging an Amiga program on the real machine

Turn on **System, Developer, Debugger**. From the next game or Workbench you start, the A1200 speaks the GDB protocol. It listens on its own address only, so you come to it through SSH:

```sh
ssh -L 2345:127.0.0.1:2345 root@THE-ADDRESS     # leave this running
m68k-elf-gdb -ex 'target remote :2345'
```

With `gdb-multiarch`, type `set architecture m68k` and `set endian big` first.

Connecting stops the Amiga, and `detach` lets it go on. Breakpoints, stepping, registers and memory work as you know them from GDB. There is more, which is Amiberry's own work. `monitor capabilities` lists it:

| Command | What it is for |
|---|---|
| `monitor tasks` | What AmigaOS is running |
| `monitor process-break name NAME` | Stop as a program with this name starts |
| `monitor watch range ...` | Stop as something reads or writes an address |
| `monitor dma-watch ...` | The same for the blitter, the copper, the sprites or the sound |
| `monitor exception-mask ...` | Stop at a crash |
| `monitor history` | The last instructions before this one |
| `monitor guest-output` | Text your program prints for the debugger |
| `monitor input ...` | Press keys and move the joystick from your computer |

The full description is in [Amiberry's wiki](https://github.com/BlitterStudio/amiberry/wiki), under GDB Remote Debugging.

- **You can always leave at the TV.** The pause menu and the Home button work while the Amiga is held.
- **Nothing can be saved while it is held,** because the machine is in the middle of a frame.
- If your computer drops off the network, the A1200 notices within a minute or two and the game goes on.
- It costs nothing when it is off.

## Getting your program onto the A1200

- **Connect to a Computer** (System menu) makes the stick's Games folder a network drive: `smb://overberry.local`, or `\\overberry` on Windows. Put a disk image or an archive there, and it joins the shelf ten seconds after the copying is done.
- **A floppy image** can go into the drive of a running Workbench: Home, Floppy drive.
- **Over SSH,** copy into `/mnt/games`, then System, Check for New Games.
- **Inside Workbench,** the Amiga's own FTP program reaches your computer: the Amiga has a `bsdsocket.library` that uses the A1200's network.
- **USB serial adapters** are the Amiga's serial port, at the speed the program sets, for a terminal or a null modem cable.

**Test on more than one Amiga:** press I on your program and change the model, Kickstart, processor or Timing. Cycle-exact is the closest to the real chips.

## How a game gets its Amiga

These have a say, and the higher one wins:

1. What the owner chose on the game's settings page
2. What is known of the game: the catalogue on the stick, a list of floppies known by their contents, or for a WHDLoad game the [list of WHDLoad games](#the-list-of-whdload-games)
3. The file's name: `AGA`, `A1200`, `[KS2.0]`, `[KS3.0]`, `68020`, `68040`, `CD32`
4. The kind of file: a floppy gets an Amiga 500, WHDLoad and hard disks an Amiga 1200, a CD a CD32
5. What the Amiga model has
6. What every game gets

The settings page shows the answer and where it came from. Player and page use the same code for it, so they can't say different things.

**Names that help:**

| In the name | What it does |
|---|---|
| `(Disk 1 of 3)` | The disks are one game. For hard disks too: all are in from the start |
| `-A`, `-B` at the end | The same, as demos are named |
| `[KS2.0]`, `[KS3.0]` | An Amiga 500+, an Amiga 1200 |
| `_68040` | That processor |
| `[v NAME]` | A copy with a virus: it stays write-protected |

**A `.uae` or `.cfg` beside a hard disk** with the same name is read for a few things only: the processor, Zorro III memory up to 64 MB, whether it has the JIT, the Kickstart by its name, and more hard disks on the same stick. Those are `hardfile2=` lines, with the path as the stock firmware has it: `/tmp/mnt/usb0/`.

## The list of WHDLoad games

The A1200 comes with a list of more than 11,000 WHDLoad packages with the settings for each. It began as Amiberry's. You can bring a newer one: put `whdload_db.json` in `OVERBERRY/WHDLoad` on the stick. It is used if its date is not older than the one inside.

```json
{
  "schema_version": 2,
  "overberry_built": "2027-01-02T12:00:00Z",
  "games": [
    {
      "filename": "MyGame_v1.0",
      "sha1": "the SHA-1 of the .lha",
      "name": "My Game",
      "subpath": "MyGame",
      "slave_default": "MyGame.slave",
      "slaves": [{"filename": "MyGame.slave", "datapath": ""}],
      "hardware": {"primary_control": "joystick", "port0": "joy", "port1": "joy", "clock": "14", "ntsc": true}
    }
  ]
}
```

A game is found by the archive's SHA-1, or else by its file name. In `hardware`:

| Word | Values |
|---|---|
| `cpu` | `68000`, `68020`, `68030`, `68040` |
| `clock` | `7`, `14`, `25`, `max` |
| `jit`, `ntsc`, `cpu_exact` | `true` or `false` |
| `chipset` | `aga` |
| `blitter` | `immediate`, for games that wait wrongly for the blitter |
| `z3_ram` | Megabytes |
| `port0`, `port1` | `joy`, `mouse`, `cd32` |

Better settings for a game are welcome as an [issue](https://github.com/jattree/overberry/issues). They help everybody, and need no new firmware.

**WHDLoad itself** can be replaced in the same way: put a newer one in `OVERBERRY/WHDLoad`.

## The catalogue

`OVERBERRY/library.sqlite3` is what the shelf shows. The A1200 makes it by itself from your `games` folder, and brings it in line at each start: games that came, went or moved. It never throws away what it knows of a game.
A tool on your computer can add titles, covers and descriptions to it, and they stay.

It is a plain SQLite database, with `PRAGMA application_id` 1397774386 and `PRAGMA user_version` 1. Paths are from the top of the stick, like `Games/amiga/whdload/MyGame_v1.0.lha`.

| Table | What it holds |
|---|---|
| `games` | One row for each file: `path`, `title`, `search` (the title in small letters, without "The"), `letter`. The columns `art` and `pok` can stay empty |
| `collection` | One row with the number of this catalogue. Keep it: favourites and settings hang on it |
| `shelf_identity` | Which entry a file belongs to: `path`, `entry` |
| `titles` | One row for each entry: `entry` (a number of your own), `title`, `details` ("1991 · Gremlin"), `description` (up to 900 bytes) |
| `covers720` | The box: `entry`, `width`, `height`, `rgb`. At most 208 by 244 |
| `shelf_art` | More pictures: `entry`, `kind`, `width`, `height`, `rgb`. Kind `screen` is 256 by 192, `back` is 440 high |
| `discovery` | For Genres & Years and Same Publisher: `path`, `publisher`, `genre`, `year`, `machine` |
| `clips` | Videos by title: `title`, `file`, `credit`, `source` |
| `guide_books` | Which file has which guide: `path`, `file` |
| `spare`, `copies` | Which copies stand behind another one, and what tells them apart |

Pictures in `rgb` are three bytes a dot, from the top left, packed with zlib.

**Two rules:**

- Work on a copy on your computer, and put it back whole. Never write to the file while the stick is in a running A1200.
- Keep `path` as it is. Favourites, settings and saves hang on it.

This gives a game a title, a description and a box. It needs Python with Pillow. Start the A1200 with the game on the stick first, so that the game is in the catalogue.
A catalogue that the A1200 made has only the `games` table and two small ones. The first lines add the others, all of them together, because the shelf looks for the set.

```python
import sqlite3, zlib
from PIL import Image

db = sqlite3.connect("library.sqlite3")
db.executescript("""
CREATE TABLE IF NOT EXISTS titles(entry INTEGER PRIMARY KEY, title TEXT, details TEXT, description TEXT,
                                  cover BLOB, recording TEXT, range_file TEXT, credits TEXT);
CREATE TABLE IF NOT EXISTS matches(path TEXT PRIMARY KEY, md5 TEXT, tosec TEXT, entry INTEGER) WITHOUT ROWID;
CREATE TABLE IF NOT EXISTS shelf_identity(path TEXT PRIMARY KEY, entry INTEGER) WITHOUT ROWID;
CREATE TABLE IF NOT EXISTS shelf_art(entry INTEGER, kind TEXT, width INTEGER, height INTEGER, rgb BLOB,
                                     PRIMARY KEY(entry, kind)) WITHOUT ROWID;
CREATE TABLE IF NOT EXISTS covers720(entry INTEGER PRIMARY KEY, width INTEGER, height INTEGER, rgb BLOB);
""")

# the path as the A1200 wrote it
path, = db.execute("SELECT path FROM games WHERE path LIKE '%/MyGame_v1.0.lha'").fetchone()
entry, = db.execute("SELECT coalesce(max(entry), 0) + 1 FROM titles").fetchone()

box = Image.open("box.jpg").convert("RGB")
box.thumbnail((208, 244))

with db:
    db.execute("INSERT INTO titles(entry, title, details, description) VALUES(?,?,?,?)",
               (entry, "My Game", "2027 · Me", "What it is about."))
    db.execute("INSERT OR REPLACE INTO shelf_identity VALUES(?,?)", (path, entry))
    db.execute("INSERT OR REPLACE INTO covers720 VALUES(?,?,?,?)",
               (entry, box.width, box.height, zlib.compress(box.tobytes())))
    db.execute("UPDATE games SET title = 'My Game', search = 'my game', letter = 'M' WHERE path = ?", (path,))
```

Two versions of a game go in one place like this. `best` is the one on the shelf, and the labels are what the list of versions shows:

```sql
CREATE TABLE IF NOT EXISTS spare(path TEXT PRIMARY KEY, best TEXT NOT NULL) WITHOUT ROWID;
CREATE TABLE IF NOT EXISTS copies(path TEXT PRIMARY KEY, label TEXT, place INTEGER) WITHOUT ROWID;
INSERT INTO spare  VALUES('Games/amiga/MyGame_v0.9.lha', 'Games/amiga/MyGame_v1.0.lha');
INSERT INTO copies VALUES('Games/amiga/MyGame_v1.0.lha', 'Version 1.0', 0), ('Games/amiga/MyGame_v0.9.lha', 'Version 0.9', 1);
```

**For one game, you don't need any of this.** A picture beside it does the same: see [the user manual](USER-MANUAL.md#8-box-art-videos-guides-and-music).

## Guides

A game's manual, cheats, maps and solution are one file: `OVERBERRY/Guides/LETTER/NAME.book`. The row in `guide_books` says which game it is for. It is read a page at a time, so a manual of 200 scanned pages opens at once.

| Bytes | What |
|---|---|
| 8 | `OBGUIDE1` |
| 4, 4 | How many documents (up to 128) and how many pages (up to 4,096) |
| 160 for each document | Kind (1), 1 if it has pictures (1), pages (2), its first page (4), its name in UTF-8 ended with a zero (152) |
| 20 for each page | Width, height, colours, spare (2 each), where it is in the file, its bytes there, its bytes unpacked (4 each) |
| The rest | The pages |

Numbers are little-endian. Kinds: 1 manual, 2 cheats, 3 maps, 4 solution. A text document has one page: UTF-8, packed with zlib, with width, height and colours 0. A picture is a JPEG as it is, with colours 0, or else a palette of up to 256 colours, three bytes each, followed by a byte a dot, both packed with zlib.
A picture is at most 4,096 dots on a side and 8,388,608 dots in all, a text at most 2 MB, and a page at most 12 MB in the file. If one page is over that, its whole document is left out.

This makes a book with one text in it:

```python
import struct, zlib

text = "MY GAME\n\nPress fire to start.\n".encode()
packed = zlib.compress(text)
head = 8 + 8 + 160 + 20

with open("my-game.book", "wb") as f:
    f.write(b"OBGUIDE1" + struct.pack("<II", 1, 1))
    f.write(struct.pack("<BBHI152s", 1, 0, 1, 0, "Manual".encode()))
    f.write(struct.pack("<HHHHIII", 0, 0, 0, 0, head, len(packed), len(text)))
    f.write(packed)
```

Then tell the catalogue whose guide it is. The path of the book is from the top of the stick too:

```python
import sqlite3

db = sqlite3.connect("library.sqlite3")
with db:
    db.execute("CREATE TABLE IF NOT EXISTS guide_books(path TEXT PRIMARY KEY, file TEXT) WITHOUT ROWID")
    path, = db.execute("SELECT path FROM games WHERE path LIKE '%/MyGame_v1.0.lha'").fetchone()
    db.execute("INSERT OR REPLACE INTO guide_books VALUES(?,?)", (path, "OVERBERRY/Guides/M/my-game.book"))
```

## Saves

- `OVERBERRY/Saves.img` is an ext4 file system of 1 GB. On Linux you can look into it with `debugfs`, or mount it.
- Each game has a folder in it with its four states, `slot0.fjs` to `slot3.fjs`.
- `amiga/` has what games wrote: WHDLoad's saves, CD32 memory, and floppies. A written floppy is an extended ADF named after the disk and the checksum of its contents.
- Newer versions of OverBerry read the states that older ones made.

## Controllers

A `gamecontrollerdb.txt` at the top of the stick or in `OVERBERRY` is read by the shelf and by every player. It is the same format as [SDL's list](https://github.com/mdqinc/SDL_GameControllerDB). The last line for a controller counts.

## OverArch

A system is known by its folder in `games`: `games/snes`, `games/Super Nintendo` and `games/sfc` are all the same. The Systems page (Y, on OverArch's shelf) says which folder each one wants.

- **ROMs of the systems** go in `overarch/roms`, in any folders, under any name. They are known by size and CRC-32. When one is missing, the game says the name it is usually called by.
- **A playlist** (`.m3u`) makes several disks one game.
- **Saves and disks:** a game that writes on its disk writes on a copy. Your file is never changed.
- **Cores** are built from source for this processor, with the changes in the source package. There is no way to add a core from the stick.

## Updates

`overberry.fwu` is one signed file with everything in it.

- It is checked with our public key before anything is written. The A1200 takes only updates that we signed.
- There are two places for the system. An update goes into the one that is not running, is read back, and only then chosen. If the power goes before that, nothing has changed.
- The emulators of OverSpec and OverArch are five read-only packs, each named by its SHA-256. Both systems use the same ones, and only packs that changed are fetched and written.
- If the new system fails to come up two times, the A1200 goes back to the other one and says so on the shelf.
- **Check for Online Update** reads `overberry-update.json` from the newest [release](https://github.com/jattree/overberry/releases/latest), which is signed too.

## The source

`overberry-source.tar.xz` on the [download page](https://github.com/jattree/overberry/releases/latest) has our changes to Linux, U-Boot, Trusted Firmware-A, Amiberry and the cores, the configurations, how they are built, and the source of the installer.
`overberry-source-others.tar` has the same programs as their makers publish them.

Each change is a patch with a few lines at its top that say what was wrong, why, and how it was checked. If you work on Amiberry or WinUAE yourself, help yourself: that is what they are for.

On Linux, in `firmware/mainline`:

```sh
./fetch-sources.sh      # by checksum
./make-sysroot.sh
./build-boot.sh
./build-kernel.sh device
./build-core.sh
```

## Reporting a fault

In the game, press Home and choose **Save a report**. `OVERBERRY/Reports` then has a text and a picture. The text has:

- which copy of the game it is, by size and CRC-32
- every setting, and who chose it
- how fast it ran, ten seconds at a time: speed, the time a frame took, frames that were late, gaps in the sound
- the processor's clock and heat, and what the TV was set to

It names no folders, no network and no controllers, so you can put it in a public [issue](https://github.com/jattree/overberry/issues).
