# OverBerry user manual

For THE A1200 with OverBerry 0.9.118. To put it on your A1200 first, see [How to install](https://github.com/jattree/overberry/releases/latest) on the download page.
If you write programs or make tools, there is a [developer manual](DEVELOPER-MANUAL.md) too.

**Contents**

1. [The first five minutes](#1-the-first-five-minutes)
2. [Your USB stick](#2-your-usb-stick)
3. [Finding your way on the shelf](#3-finding-your-way-on-the-shelf)
4. [While you play](#4-while-you-play)
5. [Saves](#5-saves)
6. [Settings for one game](#6-settings-for-one-game)
7. [Workbench](#7-workbench)
8. [Box art, videos, guides and music](#8-box-art-videos-guides-and-music)
9. [Controllers, mouse and keyboard](#9-controllers-mouse-and-keyboard)
10. [Picture, sound and speed](#10-picture-sound-and-speed)
11. [The network](#11-the-network)
12. [OverSpec and OverArch](#12-overspec-and-overarch)
13. [Updates, backups and going back to stock](#13-updates-backups-and-going-back-to-stock)
14. [When something is wrong](#14-when-something-is-wrong)
15. [Every key on one page](#15-every-key-on-one-page)

---

## 1. The first five minutes

What you see on the TV is **Fogjaw**, the shelf. It has your games on it, and everything else is in its menu.

- **Arrows** move. **Enter** plays. **Space** opens the menu. **Esc** goes back.
- With a controller: the D-pad moves, **A** plays, **Start** opens the menu, **B** goes back.
- The row of letters jumps through your games. Press Enter or Down to go from the letters to the games.
- **In a game, press the Home button** on the side of the case, or F12. That is the pause menu: save, rewind, restart and back to the shelf.
- **Before you pull the stick out,** choose System, Safely Eject USB. Your saves are on it.

The bottom line of the screen always says which keys do something where you are.

![The shelf in the Cinema Glass theme: a game's box, its description, and its video behind it](images/shelf-cinema-glass.jpg)

## 2. Your USB stick

Use a stick or a USB drive formatted as **exFAT**. Unpack `overberry-stick.zip` from the [download page](https://github.com/jattree/overberry/releases/latest) onto it: it makes every folder, with a note in each of what goes there.

| Folder | What goes in it |
|---|---|
| `games/amiga` | Your Amiga games, in any folders of your own |
| `games/amiga/demos` | Demos, for a shelf of their own |
| `games/...` | Games for the other systems, one folder for each, see [chapter 12](#12-overspec-and-overarch) |
| `games/music` | Amiga music for the shelf |
| `overberry/kickstarts` | Your Kickstart ROMs, under any name |
| `overberry/workbench` | Your Workbenches, up to 32. Put the disk files right in this folder, not in folders of their own |
| `overberry/updates` | An update, if your A1200 has no network |
| `overarch/roms` | ROMs that other systems need, all together, under any name |

Capital and small letters make no difference.

**What plays:**

| Kind | Files |
|---|---|
| Floppy disks | `.adf` `.adz` `.dms` `.ipf` `.fdi`. Unpack a `.zip` first, or it won't be on the shelf |
| WHDLoad | `.lha` |
| Hard disks | `.hdf` `.vhd` |
| CD32 and CDTV | `.chd`, or `.cue` with its `.bin` or `.iso` |

- **A game on several disks** is one game on the shelf when its files are named as a set: `Name (Disk 1 of 3).adf`. Demos named `Name-A.dms` and `Name-B.dms` are a set too.
- **Kickstarts:** without them hardly any Amiga game starts. You own a set. The installer copies it out of the backup of your A1200.
- **New games are found at each start,** and with Check for New Games in the System menu. A game you move to another folder keeps its saves, favourites and settings, as long as its file keeps its name.

## 3. Finding your way on the shelf

Your Amiga games are on four shelves: **Disks, WHDLoad, CD32 and Demos**. Keys 1 to 4 go to them, or L and R on a controller.

| To do this | Press |
|---|---|
| Find a game by any word in its name | S, then type |
| See how many Platform or Racing games you have, or what you have from 1991 | G |
| Turn the box round and read the back | C |
| Keep a game as a favourite | F |
| See all versions of a game | V, or hold Enter |
| Change a game's settings | I |

**Several versions of a game.** Where your catalogue says which files are the same game, it stands on the shelf once, and says "5 versions". Hold Enter to choose another. To see every copy, set Settings, Shelf & Startup, Copies of a Game to Every copy.
For arcade games the A1200 works this out by itself. Amiga games you copy onto a new stick each have a place of their own, until [a tool on your computer](DEVELOPER-MANUAL.md#the-catalogue) puts them together.

**Genres & Years** counts your whole collection: by genre, by year, for two players at once or in turn. Choose a line and those games are your shelf. Genres and years come with [the box art collection](#8-box-art-videos-guides-and-music).

![Genres & Years: a list of genres, each with the number of games](images/genres-and-years.jpg)

**More in the Browse menu:** Favourites, Recently Played, Surprise Me (a random game), and **Museum Mode**, which goes through your collection by itself. It can also start when nobody has touched anything for 1 or 5 minutes:
Settings, Shelf & Startup, Museum Idle Time.

**In the Game menu:** Same Publisher, Same Genre and Same Year show what belongs with the game you are on, where the shelf knows these.

### Themes

Settings, Shelf & Startup, Theme. There are seven:

| Theme | What it looks like |
|---|---|
| Cinema Glass | The game's video fills the TV, with the boxes in front. This is the one you start with |
| Classic | A bright shelf with the video in a window |
| Cover Wall | A wall of covers |
| Spine Rack | A rack of boxes seen from the side |
| Workbench | In the style of an Amiga desktop |
| Magazine Spread | A page from a games magazine, with reviews where you have them |
| 3D Boxes | The boxes standing up, in two rows |

Highlight Colour, on the same page, changes the colour of the line you are on.

| 3D Boxes | Magazine Spread |
|---|---|
| ![Eight game boxes standing in two rows](images/shelf-3d-boxes.jpg) | ![A magazine page about one game](images/shelf-magazine.jpg) |

## 4. While you play

**Press the Home button** on the side of the case, F12, or Home or Guide on a controller. A controller without such a button does it with L, R, Select and Start pressed together. The game stops and the pause menu opens. **Hold Home for a second** to go straight back to the shelf.

| In the pause menu | What it does |
|---|---|
| Resume game | Goes on |
| Save state, Load state | Keeps the game exactly as it is now. Four places for each game. If the hard disk was written to since, it says so: choose the state again to load it all the same, and the game can't write to the disk until its next start |
| Rewind gameplay | Goes back up to 40 seconds, in steps of 10 |
| Disk | Changes the disk, in a game on several disks |
| Floppy drive | Puts any floppy from your stick in the drive, for Workbench, hard disk games and games on one disk |
| Game guide | The manual, cheats, maps and solution, where you have them |
| Make this controller player 1 | If the wrong person got to press first |
| Performance overlay | How hard the A1200 is working, in a corner of the TV |
| Save a report | Keeps the details of a fault, see [chapter 14](#14-when-something-is-wrong) |
| Restart game | Starts the game again |
| Return to Shelf | Ends the game |

**Switch off whenever you like.** Press the power button in the middle of a game, and the next time you switch on, you are back in it.

**With somebody else's A1200.** Two A1200s on the same home network can play one game together, each on its own TV. Both choose the same game and then Game, Play with Another A1200. When both TVs show the same number, both press Enter.
Both need the same copy of the game, the same Kickstarts and the same version of OverBerry. Player 1's settings count on both. The game starts without your saves and high scores, and what you save in it is gone when it ends.

## 5. Saves

- **Your saves are in one file on your stick:** `OVERBERRY/Saves.img`. It goes where the stick goes. Copy it to your computer now and then.
- **Hard disks and Workbenches are written to directly,** as on a real Amiga. Copy those files too, if there is something on them that you would miss.
- **Favourites and settings are in the A1200.** System, Back Up Profile to USB puts them on your stick, together with your saves.
- **Save states** work for Amiga games of every kind, and for your Workbench.
- **High scores and saved games on floppies are kept,** but your disk's own file is never changed. What the game writes is kept with your other saves. To play from the disk as it came,
  set Saves on floppies to Off in the game's settings.
- **The room it takes:** 1 GB, made once when you first put the stick in. Your stick needs 1.5 GB free for that. Without it, saves stay in the A1200.
- **System, Back Up Profile to USB** writes your saves, favourites and settings to the stick in one file, and Restore Profile from USB brings them back.

## 6. Settings for one game

Press **I** on a game. Leave everything on **Auto** and the game gets what is best known for it. The page shows what that is and where it comes from: the game's file, the list of games, the Amiga model, or your own settings.

![The settings of one game, each on Auto with its value and where it came from](images/game-settings.jpg)

| Setting | What you can choose |
|---|---|
| Version | Which copy Enter plays, if you have more than one |
| Amiga model | Amiga 500, 500+, 600, 1200, 4000 or CD32 |
| Kickstart | Any Kickstart of yours that fits the model. Choose the model first: on Auto and CD32 the Kickstart is chosen for you |
| Chip, Slow, Fast and Zorro III RAM | How much memory |
| TV | PAL (50 Hz) or NTSC (60 Hz) |
| CPU and CPU speed | 68020 to 68060, and 7 MHz to as fast as it goes |
| Timing | Fast, or Cycle-exact, which is as the real chips did it, and slower |
| Floppy speed | Turbo, or as slow as a real drive, for disks that are fussy |
| Saves on floppies | Kept, or Off |
| WHDLoad options | For WHDLoad games: show WHDLoad's own window first, for trainers and the like |
| Picture | See [chapter 10](#10-picture-sound-and-speed) |
| Controller | Joystick, joystick with jump on button 2, CD32 pad, mouse, or keys you choose |

**Del puts everything back to Auto.** You can't break a game here.

**A game that does not start:** try another version of it first (hold Enter). Then try another Amiga model, and after that Timing on Cycle-exact.

## 7. Workbench

Put your own Workbench in `OVERBERRY/Workbench` on the stick, as a hard disk file (`.hdf` or `.vhd`) or as its floppies. The one that came with your A1200 is there too, once the installer has copied it out of your backup.

**To start it:** Space, Boot Computer, Workbench. You get a list of all your Workbenches. Enter starts one. **Right or I opens its settings,** the same as a game's: memory, processor, Kickstart, TV and the rest.
A name with a version in it, such as `Workbench 1.3`, gets the right Amiga and Kickstart by itself.

![The settings of a Workbench: Amiga model, Kickstart, memory, processor and more](images/workbench-settings.jpg)

- **In HD:** a Workbench on an Amiga 1200 or 4000 has a graphics card, for big screens with many colours.
- **Installing programs from floppies:** press Home, choose Floppy drive, and pick the floppy. Its icon appears on the Workbench. What the Amiga writes on it is kept in your saves, and the file on your stick stays as it was.
- **On the internet:** the Amiga's own browser, FTP and IRC programs use THE A1200's network. To keep it off the network: Settings, Amiga Connections, Amiga on the Network.
- **Start with Workbench:** Settings, Shelf & Startup, Start with. For one start only, hold W while the A1200 starts. Hold S for the shelf.
- **Save state and rewind work here too.**
- **A Workbench made for the stock firmware** keeps its set-up: the `.uae` file beside it is read.
- **Amiga Unix:** an installed Amiga Unix disk in the same folder starts on an Amiga 3000, with your own Kickstart for it. It has no settings page, save state or rewind. Before you leave it or switch off, log in as root, type `shutdown -y -g0 -i0` and wait for "halted". Its disk can be damaged otherwise.

![The pause menu over Workbench, with Floppy drive chosen](images/floppy-drive.jpg)

**MIDI and serial:** a USB MIDI keyboard is the Amiga's MIDI, and a USB serial adapter is its serial port. Plug them in before you start the program.

## 8. Box art, videos, guides and music

**No pictures come with OverBerry.** A game without them still has a place on the shelf, with its name on a drawn disk, CD or drive. There are two ways to add them:

- **For thousands of games at once:** a collection of box art, videos and manuals is in [issue 44](https://github.com/jattree/overberry/issues/44). Which of its files you need is in [issue 62](https://github.com/jattree/overberry/issues/62). The shelf finds the pictures by the title in the name of your game's file.
  - Put the folders at the top of the stick, not inside another folder. When you open the stick you see `games`, `overberry`, `overspec` and `overarch`.
  - **If the stick has been in the A1200 before, let the PC replace the files that are already there.** The one that matters is `overberry/library.sqlite3`, 4 GB: the A1200 makes a small one of its own, and with that one there are no pictures. Your games are added again at the next start, and your saves stay. Favourites and the settings you made for single games start anew, so it is best done early.
- **For one game:** put a file beside it, with the game's whole file name and a bit more:

| File | What it is |
|---|---|
| `TurricanII_v1.3_0451.lha` | The game |
| `TurricanII_v1.3_0451.lha.jpg` or `.png` | The front of its box |
| `TurricanII_v1.3_0451.lha.screen.jpg` or `.png` | A picture of the game in play |
| `TurricanII_v1.3_0451.lha.mp4` | A video. It plays behind the shelf |

- Pictures can be up to 4 MB, and up to 2000 by 2000.
- Videos are H.264 with AAC sound, up to 768 by 576.

**Guides:** the manual, cheats, maps and solution of a game can be read on the TV, in the pause menu or with Game, Maps & Instructions. They are `.book` files in `OVERBERRY/Guides`, with a line in the catalogue for each. The [developer manual](DEVELOPER-MANUAL.md#guides) says how one is made.

**Your own music:** put MOD, MED, OctaMED, XM, S3M or IT files in `Games/Music` and choose Settings, Shelf & Startup, Shelf Sound, Your music. It plays while you browse.

## 9. Controllers, mouse and keyboard

- **USB controllers work when you plug them in,** in the middle of a game too. Xbox, PlayStation, Nintendo and Logitech pads, THEGamepad, THEC64 Joystick and plain USB joysticks.
- **The first one you press is player 1.** The next one is player 2.
- **The shoulder buttons are the mouse's buttons,** for intros that wait for a click.
- **Bluetooth:** plug in a USB Bluetooth adapter, then Settings, Bluetooth, and hold the pairing button on the controller.
- **If a controller does the wrong thing:** Settings, Controller Setup asks for left, right, up, down and fire. From then on it works that way everywhere. You can also put a `gamecontrollerdb.txt` at the top of the stick.
- **No mouse?** Set Controller to Mouse in the game's settings. The D-pad or stick moves the pointer. In Workbench and in WHDLoad's own window, the keyboard can do it: hold the left Amiga key and press the cursor keys, with Shift to go faster. Left Amiga and left Alt together click.

## 10. Picture, sound and speed

**Settings, Television:**

| Setting | What it does |
|---|---|
| Resolution, Refresh rate | Auto is right for nearly every TV. A game made for America switches the TV to 60 Hz while it runs |
| Picture | 4:3 as it was, Smart crop to fill the height, 16:9, Whole frame with its borders, or Pixel perfect |
| CRT look | Off, Scanlines, or CRT |
| Overscan | If your TV cuts off the edges |
| Test card | Shows whether the edges, colours and sound are right |

**Settings, CPU Speed:** 1488 MHz is normal. 1320 stays coolest. 1800 is for the heaviest games, and gets warmer. This is THE A1200's own processor, not the Amiga's: that is in each game's settings.

**Roland MT-32 and CM-32L music:** put your own Roland ROMs in `OVERBERRY/Kickstarts`, as `MT32_CONTROL.ROM` and `MT32_PCM.ROM`, or `CM32L_CONTROL.ROM` and `CM32L_PCM.ROM`. WHDLoad games with MT32 in their name then play it.

## 11. The network

THE A1200 has no network of its own, so you need a USB adapter: Wi-Fi or a cable. The [README](README.md#for-the-technically-minded) lists the ones we use. Settings, Wi-Fi & Network joins your network.

With it you can:

- **Update** without a computer: System, Software Updates.
- **Copy games without taking the stick out:** turn on System, Connect to a Computer. The TV shows an address, a password and a code.
  - On a computer, open `\\overberry` (Windows) or `smb://overberry.local` (Mac and Linux). The name is `amiga`, with the password on the TV. Your games folder is there.
  - On a phone, open `http://overberry.local` and type the code. You can look through your games, start one on the TV, or add a file.
- **Take your Amiga online,** see [chapter 7](#7-workbench).
- **Play with another A1200,** see [chapter 4](#4-while-you-play).

Connect to a Computer is for your home network. Turn it off when you don't need it.

## 12. OverSpec and OverArch

These two screens appear by themselves when there are games for them on your stick. Go to them with **Tab**, the right stick on a controller, or Go to in the menu. Themes, search and favourites work as on the Amiga's screen. So do saves and rewind, apart from a few games that can't be saved or are too big to rewind. Their pause menu leaves those lines out.

| OverSpec | OverArch |
|---|---|
| ![OverSpec: the Top 500 shelf](images/overspec.jpg) | ![OverArch: the C64 shelf](images/overarch.jpg) |

**OverSpec** is for the ZX Spectrum and the Spectrum Next. Games go in `games/spectrum`, and for the Next in `games/spectrum/next`. Next games that are a `.nex` file are found by themselves. For one that starts with another file, write that file into `overspec/next/games.txt`, one on each line, such as `Orb/orb.bas`. OverSpec opens on the Top 500: the best rated Spectrum games among the ones you have.

**OverArch** is for more than seventy other systems and game engines:

- **Consoles:** NES, SNES, N64, Master System, Mega Drive, Mega CD, 32X, Dreamcast, SG-1000, PlayStation, PC Engine and its CD, SuperGrafx, 3DO, Neo Geo CD, Atari 2600, 5200 and 7800, ColecoVision, Intellivision, Vectrex, Odyssey2, Channel F, Virtual Boy
- **Handhelds:** Game Boy, GBA, Game Gear, Lynx, PSP, Neo Geo Pocket, WonderSwan, Pokemon Mini, Supervision, Game & Watch, Arduboy
- **Computers:** C64, C128, VIC-20, Plus/4, PET, Atari 8-bit, Atari ST, Amstrad CPC, ZX81, MSX, MS-DOS, PC and XT, Macintosh, Sharp X1 and X68000, NEC PC-88 and PC-98, Thomson, Enterprise, Galaksija, Elektronika BK
- **Arcade,** and laser disc games
- **Games with an engine of their own:** DOOM, Quake, Quake II, Quake III, Duke Nukem 3D, Wolfenstein 3D, Tomb Raider, Cave Story, OutRun, ScummVM, OpenBOR and more
- **Small game machines that never were:** PICO-8, TIC-80, WASM-4, CHIP-8 and others

On OverArch's shelf, press **Y** for the Systems page. It lists every system and says which folder its games go in. To get there the first time, put one game on your stick, such as a C64 one in `games/c64` or a Super Nintendo one in `games/snes`.

**Some systems need ROMs of their own.** They are not included. Put yours in `overarch/roms`, all together, under any name: they are known by what is in them. If one is missing, the game says which.

**Each system has settings of its own,** and every one has Game speed, from 50 to 150%. That and Cheats are in the pause menu too.

## 13. Updates, backups and going back to stock

**Updates:** System, Software Updates, Check for Online Update. It shows what is new, and installs nothing until you say so.
Without a network, put `overberry.fwu` in `OVERBERRY/Updates` on your stick and choose Update from USB.

- Your games, saves and settings stay.
- The version you have stays in the A1200 beside the new one. If the new one does not come up, leave the A1200 on: after two tries it goes back to the old one by itself.

**Going back to stock:** keep the backup that the installer made. It is your way back, and it only fits your own A1200.

- **With a computer:** choose Restore original stock firmware in the installer.
- **Without one:** copy the whole backup folder to a USB drive as `OVERBERRY/Stock Backup` and choose System, Return to Stock Firmware. The drive must not be in the socket closest to the HDMI.

Your stick is not touched by either. The favourites and settings in the A1200 go with OverBerry, and so do saves made with no stick in. To keep them, choose System, Back Up Profile to USB first.

## 14. When something is wrong

| What you see | What to do |
|---|---|
| "No Kickstart found" | Put your Kickstarts in `OVERBERRY/Kickstarts`. The installer copies them out of your backup |
| A game does not start | Hold Enter and try another version. Then press I and try another Amiga model |
| A game is slow | Look it up in [What runs on OverBerry](COMPATIBILITY.md). Settings, CPU Speed, 1800 MHz helps the heaviest |
| A game does not see the controller | Press I and try CD32 pad, or Mouse, under Controller |
| My new games are not there | System, Check for New Games. Look whether they are in the `games` folder |
| No box art, or "Rebuild the artwork catalogue to use this shelf" | The stick has the A1200's own small list, not the collection's. Copy `overberry/library.sqlite3` from the collection over it, see [chapter 8](#8-box-art-videos-guides-and-music) |
| No sound or picture in part of the TV | Settings, Television, Test card |
| It stays dark after an update | Leave it on for seven minutes. It goes back to the version before by itself |

**Tell us about it.** In the game, press Home and choose **Save a report**. It puts a text and a picture in `OVERBERRY/Reports` on your stick. Add both to an [issue](https://github.com/jattree/overberry/issues).
The report says how the game ran and with which settings. It has no names of your folders, your network or your controllers in it.

## 15. Every key on one page

**On the shelf**

| Key | Controller | What it does |
|---|---|---|
| Arrows | D-pad or stick | Move |
| Enter | A | Play |
| Enter, held | A, held | Choose a version |
| Esc or B | B | Back |
| Space | Start | Menu |
| S | | Search |
| C | Back | Info and the back of the box |
| F | X | Favourite |
| | Y | Your favourites |
| V | | Versions |
| I | | Settings of this game |
| G | | Genres & Years |
| Y | | Systems, on OverArch's shelf |
| 1 to 4 | L and R | Shelves |
| Tab | Right stick, pressed | The next screen |
| Del | X | On a settings page: everything back to Auto |

**In a game**

| Key | Controller | What it does |
|---|---|---|
| Home on the case, or F12 | Home or Guide, or L + R + Select + Start | Pause menu |
| Home, held for a second | | Back to the shelf |

**As the A1200 starts**

| Key | What it does |
|---|---|
| W, held | Workbench |
| S, held | The shelf |
