# OverBerry for THE A1200

OverBerry is open community firmware for Retro Games Ltd's THE A1200, the full-size Amiga 1200 replica. It replaces the stock
system with current Linux, 64-bit Amiberry 8.6.0, and a shelf for browsing and playing your own Amiga games.

> **Unofficial community project.** Independent and non-commercial. **Not affiliated with, endorsed by, or supported by Retro
> Games Ltd, Amiga Corporation, Cloanto, or Plaion.** A modified unit is supported by the community, not by Retro Games. No
> Retro Games programs, official firmware images, Kickstart ROMs, AmigaOS/Workbench, or commercial games are distributed here.

## Where it stands (December 2026)

**In development. There is no release to download yet.** OverBerry is installed and running on our own test unit. An installer for
Windows, Mac and Linux is on the way.

## What it does

### Your games

- **Plays your own games** from a USB stick: floppy disks, WHDLoad, hard disks and CD32.
- **Runs newer WHDLoad games.** Many of today's game packs need WHDLoad 19 or 20 and stop with an error on stock's 18.7. OverBerry comes with
  20.1. Of 150 games in our collection that asked for a newer version, 148 now start (tested in OverBerry on a PC).
- **No games are included.** The 25 that came with your unit can be copied across from your own backup. All 25 start, and 23 of the 24 that
  start from a saved state hold full speed on the unit.
- **Settings for each game:** Amiga model, Kickstart, memory, processor and its speed, floppy speed, picture and controller. Leave them on Auto and
  the page shows what the game will get and where that came from.

### The shelf

- **Seven themes,** from Cinema Glass, with each game's video playing behind it, to a shelf of 3D boxes.
- **Box art, screenshots, video clips, descriptions and magazine reviews,** where you have added them. A tool for your PC finds the real titles, years
  and covers for the games on your stick.
- **Game guides:** the manual, cheats, maps and solution, on the TV, made from your own collection by a tool for your PC.
- **One place for each title.** Hold Enter to pick from its other versions.
- **Search** by any word in a title.
- **A museum tour** that moves through your collection by itself.
- **In English, Spanish and Russian.**

### Picture and sound

- **4:3, 16:9, smart crop or the whole frame,** with scanlines or a CRT look if you want them.
- **50 and 60 Hz:** the TV changes to match the game.
- **Roland MT-32 and CM-32L music** in WHDLoad games made for it, such as King's Quest V, with your own Roland ROMs.

### While you play

- **Save, rewind, and restart the game** from the pause menu.
- **Switch off in the middle of a game** and go back into it next time.
- **Saves stay on your USB stick,** so they go where it goes.
- **Plug a controller in at any time.** Its shoulder buttons are the mouse buttons too, for the intros that wait for a click.
- **A performance overlay** shows how hard the machine is working, and **Save a report** keeps the details of a game that goes wrong.

### Workbench

- **Your own Workbench,** from your unit or made on a PC, with the Kickstart you choose. AmigaOS 3.1.4 and 3.2 are supported with your own copy
  (3.2.3 has been started on a PC, not on the unit yet).
- **A graphics card,** for Workbench in HD.
- **The Amiga online:** its own web browser, FTP and IRC programs use the unit's network.
- **Start straight into Workbench,** if you would rather not see the shelf.

### The system

- **Wi-Fi, wired network and Bluetooth controllers,** through USB adapters.
- **Signed updates** from a USB stick, which leave the previous version in place.
- **SSH,** with your own key. Off until you add one.
- **A debugger for people who write Amiga programs,** which AI assistants can use too, through amiga-mcp.

## What is different from the stock firmware

| | Stock | OverBerry |
|---|---|---|
| Emulator | Retro Games' version of Amiberry-Lite 5.8.10, 32-bit | Amiberry 8.6.0, 64-bit |
| WHDLoad | 18.7, from 2021 | 20.1, from October 2026. Put a newer one on your stick and it is used instead |
| Linux | 3.10, from 2015 | 7.4 (release candidate) |
| MT-32 music | No | With your own Roland ROMs |
| Network | Turned off | USB Wi-Fi and USB Ethernet adapters |
| Bluetooth controllers | Turned off | With a USB Bluetooth dongle |
| Updates | Signed by Retro Games, no going back to an older version | Signed by us; the previous version stays on the unit and can start again if the new one fails |
| Processor speed | Its tables go to 1488 MHz or more | 1320 MHz for now; 1488 MHz has passed first tests |
| Games included | 25 | None. You can copy the 25 across from your own unit's backup |

## What you need to install it

There will be an installer for Windows, Mac and Linux. This is what to have ready.

You need a computer and a cable **once**. After that, updates go on from a USB stick or over the network.

- **A USB-A to USB-A cable** (a normal USB plug on both ends) that carries data. The USB-C cable in the box is for power and does not do
  this job.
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

Both ends of this cable can supply power, so unplug it when you are not using it.

### Going back to stock

You can put the stock firmware back at any time from the backup of your unit. We have done this on a real unit.

## USB hardware we have tested

These have been used on a real THE A1200 running OverBerry:

| What | Model | USB ID | Result |
|---|---|---|---|
| Wi-Fi | TP-Link TL-WN725N (Realtek RTL8188EU) | `0bda:8179` | Works, and rejoins your network at start-up |
| Bluetooth | CSR8510 A10 dongle | `0a12:0001` | Works |
| Controller | Xbox pad over Bluetooth, through that dongle | | Pairs, and stays paired |
| Joystick | A generic USB one (shows up as "Microntek") | | Works, also when plugged in during a game |
| USB stick | SanDisk Cruzer, exFAT | `0781:5530` | Works |
| Mouse | A generic USB optical mouse | `0000:3825` | Recognised |

These should work, because the drivers are there, but **we have not tried them on a unit**:

- **Wi-Fi:** other dongles with Realtek RTL8188FU, 8192CU, 8192EU, 8192FU, 8723AU, 8723BU or 8710BU chips
- **Wired network:** adapters with ASIX, Realtek RTL8152/8153 or SMSC chips
- **Bluetooth:** Broadcom BCM20702 dongles, and Realtek RTL8761BU ones, which need two extra files on the stick
- **Controllers:** wired Xbox, PlayStation, Nintendo and Logitech pads

Dongles are sold with different chips under one model name. Go by the chip or the USB ID, not the name on the box.

## Known issues

- Reshoot Proxima 3 does not reach full speed yet.

## Your files stay yours

Kickstarts, Workbench and games are read from your own unit's backup or your own USB stick, and are never part of OverBerry.
OverBerry is built on open source software, including [Amiberry](https://github.com/BlitterStudio/amiberry), Linux and U-Boot.
[WHDLoad](https://whdload.de) is by Bert Jahn. The source of our changes will be published with the first release.
