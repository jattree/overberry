# OverBerry for THE A1200

[![Support JonOverDoesIt on Ko-fi](https://img.shields.io/badge/Support%20JonOverDoesIt-Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/jonoverdoesit)

**Your whole Amiga collection, on your TV, on THE A1200.**

OverBerry is free community firmware for Retro Games Ltd's THE A1200. Put your games on a USB stick, plug it in, and browse them like a shelf of
real boxes. Add box art, videos and manuals from your own collection to bring it to life. Pick a game and play.

![The shelf: a game's box, what it is about, and its video playing behind it](images/shelf-cinema-glass.jpg)

- **Play your own games,** not just the 25 that came with it: disks, WHDLoad, hard disks and CD32.
- **Rewind** when it goes wrong, save anywhere, and switch off mid-game to carry on next time.
- **Read the manual, the cheats and the maps** on the TV.
- **Make it look like an old telly,** with scanlines or a CRT look.
- **Open Workbench,** and take your Amiga online.
- **Change your mind.** You can put the stock firmware back.

**[Download](https://github.com/jattree/overberry/releases/latest)** · **[User manual](USER-MANUAL.md)** · **[Developer manual](DEVELOPER-MANUAL.md)** · **[What runs on it](COMPATIBILITY.md)** · **[Issues and ideas](https://github.com/jattree/overberry/issues)**

> **Unofficial community project.** Independent and non-commercial. **Not affiliated with, endorsed by, or supported by Retro
> Games Ltd, Amiga Corporation, Cloanto, or Plaion.** A modified unit is supported by the community, not by Retro Games. No
> Retro Games programs, official firmware images, Kickstart ROMs, AmigaOS/Workbench, or commercial games are distributed here.

## Download

**[The newest release is here](https://github.com/jattree/overberry/releases/latest)**, with an installer for Windows, Mac and Linux. Read how to install it on that page first: your original firmware is saved before
anything is written. It has run on very few A1200s so far, so please [tell us](https://github.com/jattree/overberry/issues) how it goes on yours.

The Amiga comes first. Two more screens come with OverBerry. Each shows up only if you put games for it on your stick, so with Amiga games alone all you see is the Amiga:

- **[OverSpec](https://github.com/jattree/overberry/issues/37)** for the ZX Spectrum and the Spectrum Next. It opens on the Top 500, the best rated Spectrum games among the ones you have.
- **[OverArch](https://github.com/jattree/overberry/issues/35)** for consoles, other home computers and arcade games. Most of the Nintendo 64 games we timed run at close to full speed.

Some of those machines need ROMs of their own, which are not included. Copy yours into `overarch/roms` on the stick, under any name.

## More than a launcher

What you see on the TV is **Fogjaw**. It looks like a shelf of games, and a launcher would stop there: show a list, start an emulator, and wait until it ends. Fogjaw is the whole machine, from the moment the power comes on.

- **It knows your games.** It works out which Amiga a game wants, from a list of more than 11,000 WHDLoad packages, from what is on a floppy, and from the file's name. The settings page shows each answer and where it came from.
- **It stays with you while you play.** Save, rewind, change the disk, read the manual or look at a map, all over the paused game and in the same style.
- **It remembers.** Switch off in the middle of a level and you are back in it next time. Move a game's file to another folder and its saves and favourites follow.
- **It can keep the doubles together.** Five versions of a game can be one box on the shelf, with the others behind it. Arcade sets do that by themselves, and for Amiga games [the catalogue says which belong together](DEVELOPER-MANUAL.md#the-catalogue).
- **It looks after the A1200.** Wi-Fi, Bluetooth, controllers, the TV, backups and updates are all in its menu. If an update doesn't start, the version before comes back by itself.
- **It talks to your other computers.** Copy games over the network, start one from your phone, or play against somebody with an A1200 of their own.
- **It is built for this machine.** The emulator is Amiberry with more than 140 changes of our own, made and timed on THE A1200: faster drawing, and faults found in real games. There's no desktop, no RetroArch and no EmulationStation underneath.

| One game's settings, and where each comes from | Genres & Years |
|---|---|
| ![The settings page of a game](images/game-settings.jpg) | ![The genres page, with the number of games in each](images/genres-and-years.jpg) |
| **3D Boxes,** one of seven themes | **Magazine Spread,** another |
| ![Game boxes standing in two rows](images/shelf-3d-boxes.jpg) | ![A magazine page about a game](images/shelf-magazine.jpg) |
| **OverSpec,** for the ZX Spectrum and the Next | **OverArch,** for consoles, arcade and other computers |
| ![The Spectrum's shelf](images/overspec.jpg) | ![The C64's shelf](images/overarch.jpg) |

## Everything it does

The [user manual](USER-MANUAL.md) explains how to use each of these.

### Your games

- **Plays your own games** from a USB stick: floppy disks, WHDLoad, hard disks and CD32.
- **Runs newer WHDLoad games.** Many of today's game packs need WHDLoad 19 or 20 and stop with an error on stock's 18.7. OverBerry comes with
  20.1. Of 150 games in our collection that asked for a newer version, 148 now start.
- **No games are included.** The 25 that came with your unit can be copied across from your own backup. All 25 start, and 23 of the 24 that
  start from a saved state hold full speed on the unit.
- **Settings for each game:** Amiga model, Kickstart, memory, processor and its speed, floppy speed, picture and controller. Leave them on Auto and
  the page shows what the game will get and where that came from.

### The shelf

- **Seven themes,** from Cinema Glass, with each game's video playing behind it, to a shelf of 3D boxes.
- **Opens in seconds,** however large your collection: 4.5 seconds on our unit with 38,539 games. New games on the stick join it by themselves.
- **Box art, screenshots, video clips, descriptions and magazine reviews,** where you have added them. For one game it is easy: [put a picture or a video beside it](USER-MANUAL.md#8-box-art-videos-guides-and-music). For a whole
  collection, the shelf's catalogue is a plain SQLite file that [any tool can fill](DEVELOPER-MANUAL.md#the-catalogue).
- **Game guides:** the manual, cheats, maps and solution, on the TV. They are [files you can make](DEVELOPER-MANUAL.md#guides) from your own collection.
- **One place for a title's versions,** where the catalogue knows them. Hold Enter to pick another.
- **Search** by any word in a title.
- **Genres & Years:** how many Platform, Racing or Puzzle games you have, which are for two players, and which year they are from, where the catalogue knows.
- **Your own music** while you browse: MOD, MED, XM, S3M and IT files.
- **A museum tour** that moves through your collection by itself.
- **In English, Spanish and Russian.**

### Picture and sound

- **4:3, 16:9, smart crop or the whole frame,** with scanlines or a CRT look if you want them.
- **50 and 60 Hz:** the TV changes to match the game.
- **Roland MT-32 and CM-32L music** in WHDLoad games made for it, such as King's Quest V, with your own Roland ROMs.

### While you play

- **Save, rewind, and restart the game** from the pause menu. That works for floppies, WHDLoad, hard disks, CD32 and Workbench.
- **Switch off in the middle of a game** and go back into it next time.
- **Saves stay on your USB stick,** so they go where it goes.
- **High scores on floppies are kept,** and your disk's own file is never changed.
- **Two controllers plugged in, and the one you pick up plays.** The first you press is player 1.
- **Two players, two A1200s:** the same game on both, each on its own TV, over your home network.
- **Plug a controller in at any time.** Its shoulder buttons are the mouse buttons too, for the intros that wait for a click.
- **Teach it any joystick.** Press left, right, up, down and fire once on the Controller Setup page, or bring your own `gamecontrollerdb.txt`, and it works that way in the shelf and in every game.
- **A performance overlay** shows how hard the machine is working, and **Save a report** keeps the details of a game that goes wrong.

### Workbench

- **Your own Workbench,** from your unit or made on a PC, with the Kickstart you choose. AmigaOS 3.2.3 runs on the unit with your own copy,
  and 3.1.4 is supported too.
- **The same settings page a game has:** processor, memory, Kickstart, TV and controller for each Workbench.
- **A floppy drive:** put any floppy from your stick in while Workbench runs, and install your programs.
- **A graphics card,** for Workbench in HD.
- **The Amiga online:** its own web browser, FTP and IRC programs use the unit's network.
- **MIDI and serial,** with USB adapters, as the Amiga's own ports.
- **Amiga Unix,** Commodore's own, with your own disk and Kickstart.
- **Start straight into Workbench,** if you would rather not see the shelf.

### The system

- **Wi-Fi, wired network and Bluetooth controllers,** through USB adapters.
- **Connect to a Computer:** your games folder as a network drive on Windows, Mac and Linux, and a page for your phone.
- **Signed updates**, over the internet or from a USB stick, which leave the previous version in place. You see what is new before you install it.
- **Back up and restore** your saves, favourites and settings in one file.
- **SSH,** with your own key. Off until you add one.
- **A debugger for people who write Amiga programs:** stop and step a program on the real machine with GDB. See the [developer manual](DEVELOPER-MANUAL.md).

## What you need to install it

You need a computer and a cable **once**. After that, updates come over the internet or from a USB stick. This is what to have ready.

- **A USB-A to USB-A cable** (a normal USB plug on both ends) that carries data. The USB-C cable in the box is for power and does not do
  this job.
  **Only USB-C on your computer?** Use the same cable with a USB-C to USB-A adapter, the kind you would plug a USB stick into. A cable that goes straight
  from USB-C to USB-A works on some computers and not on others: of two people on Reddit who tried one, it worked for one.

  **USB-C port and the installer does not find THE A1200?** The port may not be giving any power. One owner installed OverBerry over USB-C on a PC with an
  ASUS ROG board, and had to switch the power of its USB-C ports on in the BIOS first. With that setting on Auto or Disabled it did not work. The name
  of the setting differs from board to board. A normal USB port on the same PC is the other way round it.
- **A computer** running Windows, macOS or Linux.
- **A screwdriver,** to open the case and reach the FEL button.
- **A USB stick** for your games. We use exFAT.
- **Room for a backup** of your unit's own firmware, about 550 MB a copy. This is made first. Keep it safe: it is what puts
  your unit back to stock.

### Which socket

**Use the USB socket closest to the HDMI port.** It is the only one that works for this. The other three share a hub inside the unit with the keyboard,
and the chip's recovery mode cannot be reached through them.

### Where the button is

**The case has to come off.** The FEL button is on the main board, not on the outside: a small black push button on the board's edge, in the corner
beside a screw. The board has "UBOOT" printed next to it. There is nothing to solder.

<img src="images/fel-button.jpg" width="350" alt="The corner of THE A1200's main board: a small black push button on the edge, to the right of a silver screw, with UBOOT printed below it">

### How it works

THE A1200's processor has a USB recovery mode built in, called FEL. It works whatever is in the unit's flash, so a failed install can
be run again.

1. Switch the unit off and unplug everything from it, the power supply too.
2. Open the case. Hold the FEL button and connect the cable to the computer. The cable powers the unit. **The light stays off in this mode;** that
   is normal.
3. The installer finds the unit, backs up the stock firmware, then installs OverBerry.
   If it finds nothing and you are on a USB-C port, see [what you need](#what-you-need-to-install-it): on some PCs the port gives no power until you switch that on in the BIOS.

Both ends of this cable can supply power, so unplug it when you are not using it.

### Going back to stock

You can put the stock firmware back at any time from the backup of your unit. We have done this on a real unit.

## Known issues

- A few titles are slow in places. The menu of Disposable Hero on CD32, for one, runs at about 60% of full speed, while its levels are at 100%. The others that we know of are in
  [What runs on OverBerry](COMPATIBILITY.md).

Everything we are working on, with progress, is in the [list of issues](https://github.com/jattree/overberry/issues).
**[What runs on OverBerry](COMPATIBILITY.md):** more than 10,000 WHDLoad packages, floppy titles, CD32 discs and demos tried, and more than 130 timed on a real A1200, with the progress we are making.

## For the technically minded

<details>
<summary><b>What is different from the stock firmware</b></summary>

| | Stock | OverBerry |
|---|---|---|
| Emulator | Retro Games' version of Amiberry-Lite 5.8.10, 32-bit | Amiberry 8.6.0, 64-bit |
| WHDLoad | 18.7, from 2021 | 20.1, from October 2026. Put a newer one on your stick and it is used instead |
| Linux | 3.10, from 2015 | 7.4 (release candidate) |
| MT-32 music | No | With your own Roland ROMs |
| Network | Turned off | USB Wi-Fi and USB Ethernet adapters |
| Bluetooth controllers | Turned off | With a USB Bluetooth dongle |
| Updates | Signed by Retro Games, no going back to an older version | Signed by us; the previous version stays on the unit and can start again if the new one fails |
| Processor speed | Its tables go to 1488 MHz or more | 1488 MHz. 1320 MHz, the coolest, or 1800 MHz, for the heaviest games, can be chosen instead |
| Games included | 25 | None. You can copy the 25 across from your own unit's backup |

</details>

<details>
<summary><b>USB hardware: what we use, and what is supported</b></summary>

Used on our own THE A1200 with OverBerry:

| What | Model | USB ID |
|---|---|---|
| Wi-Fi 6 | UGREEN AX900 (AIC AIC8800D80). 5 GHz, 15 MB/s to THE A1200 and 14 MB/s from it. Needs its own files on the stick once, see below | `a69c:8d80` |
| Wi-Fi 5 | "Dual Band + Bluetooth USB Adapter", BT+AC600 (Realtek RTL8821CU). 5 GHz, 19 MB/s to THE A1200 and 14 MB/s from it. Joined our network by itself when plugged in | `0bda:c820` |
| Wi-Fi 4 | TP-Link TL-WN725N (Realtek RTL8188EU). 2.4 GHz, 5 MB/s and 3 MB/s. Rejoins your network at start-up | `0bda:8179` |
| Bluetooth | CSR8510 A10 dongle | `0a12:0001` |
| Bluetooth | UGREEN Bluetooth 6.0 adapter (Barrot chip). Found at once, needs no files | `33fa:0012` |
| Controller | Xbox pad over Bluetooth. Stays paired | |
| Joystick | USB joystick (shows up as "Microntek"). Can be plugged in during a game | |
| Mouse | USB optical mouse | `0000:3825` |
| USB stick | SanDisk Cruzer, exFAT | `0781:5530` |

Also supported:

- **Wi-Fi 6:** adapters with Realtek RTL8851BU or RTL8852BU, or MediaTek MT7921U chips
- **Wi-Fi 5:** Realtek RTL8811AU, 8811CU, 8812AU, 8814AU, 8821AU, 8821CU, 8822BU or 8822CU, or MediaTek MT7610U or MT7612U
- **Wi-Fi 4:** Realtek RTL8188FU, 8192CU, 8192EU, 8192FU, 8723AU, 8723BU, 8723DU or 8710BU, MediaTek MT7601U, Ralink RT2870, RT3070 or RT73, or Atheros AR9271 or AR7010
- **Wired network:** adapters with ASIX, Realtek RTL8152/8153/8156 or SMSC chips
- **Bluetooth:** Broadcom BCM20702, Realtek RTL8761BU and Realtek RTL8821CU, which has Wi-Fi in the same dongle
- **Controllers:** wired Xbox, PlayStation, Nintendo and Logitech pads

**UGREEN AX900:** the adapter runs a few files that we may not pass on, so you copy them to your stick once.

1. Plug the adapter in and open **Settings > Wi-Fi & Network**. It says which folder the files go in: `aic8800D80` or `aic8800D80-legacy`. There are two
   versions of the chip.
2. Get the files from the driver's page. For `aic8800D80` they are [here](https://github.com/shenmintao/aic8800d80/tree/main/fw/aic8800D80), for
   `aic8800D80-legacy` they are [here](https://github.com/shenmintao/aic8800d80/tree/legacy-mcu1/fw/aic8800D80).
3. Put them in that folder in `OVERBERRY/Firmware` on your stick. The adapter starts within a few seconds.

Dongles are sold with different chips under one model name. Go by the chip or the USB ID, not the name on the box.

</details>

## Your files stay yours

Kickstarts, Workbench and games are read from your own unit's backup or your own USB stick, and are never part of OverBerry.
OverBerry is built on open source software, including [Amiberry](https://github.com/BlitterStudio/amiberry), Linux and U-Boot. The source of our changes to it is on the [download page](https://github.com/jattree/overberry/releases/latest).
[WHDLoad](https://whdload.de) is by Bert Jahn.
