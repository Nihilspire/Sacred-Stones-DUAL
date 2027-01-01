# Fire Emblem Dual 0.91 - Hotfix

A mod for *Fire Emblem: The Sacred Stones* (Game Boy Advance, Europe or North America) on two screens: the game on the main
screen, with its battlefield in real 3D if you like, and a companion page (the Link screen) on the other. The Link
screen shows the whole battlefield at once with every enemy's reach, every unit's sheet and growth rates, the convoy, a
log of the story and your supports, and each fight blow by blow as it happens. Mainly for dual-screen handhelds, but it
works on single-screen ones too, with the Link screen as a slide-out panel.

<img width="1280" height="640" alt="social-preview" src="https://github.com/user-attachments/assets/5e7ee69a-5c4a-4e7b-8050-8e2882d7b48e" />


## AI assisted?
- Feel free to skip if you feel strongly about the topic. Initial RAM mapping and code was done with assistance of
  Claude's `Opus 5.5` and `Opus 5.6` models. Code is open source so feel free to human it up if you want to.

An unofficial fan project for Android. You need your own copy of the game: nothing from the game comes with the app.

## Design Philosophy
The goal of these projects is to take the most common complaints of a game and see if they can be mitigated through more information. Old reviews, internet forums, and videos are researched beforehand to see where extra information can help. We want something that feels less like it's tacked on and more like the actual game's systems expanded.

## What it does
- **3D battlefield (3D ON GAME SCREEN):** the game screen can show the map in 3D. Walls, buildings, forests, castles
  and ships stand up, units are standing cards, and the map lies on a table spread with the game's own world map of
  Magvel. Swipe across the game screen, or use the right stick, to turn the view: it stays turned until you pick another
  CAMERA (TILT, DIORAMA, LOW, FAR, HERO). Squares in front of a wall that the game counts as wall lie in the wall's
  shadow, with a faint hatch, so they don't look like somewhere to walk. Off at first.

<img width="540" height="604" alt="01 The Battlefield Now in 3D" src="https://github.com/user-attachments/assets/90442f1c-00f0-4bd0-819b-59a005d2de14" />


- **The whole battlefield (MAP):** the entire map, live, with every unit on it, even far off screen, and a white box
  round what the game screen shows. DANGER colours every square an enemy can reach; tap one enemy to see only its own.
  Tap any unit for its card beside the map (under it on a tall screen), and tap the card for its sheet. ZOOM shows the
  map larger, following the game's camera; WHOLE brings all of it back.

<img width="540" height="604" alt="02 Danger Zones at a Tap" src="https://github.com/user-attachments/assets/43c574dd-1b7a-440b-a99e-23143190170e" />


- **Battles in 3D (BATTLES IN 3D):** fights play on a 3D stage, filmed from the side you turned the map to, with the map
  dimmed behind them. Spells light up the whole view. Level-ups stay on the stage too, and so do promotions, from choosing
  the class to its new weapon.

<img width="540" height="604" alt="03 Fights on a 3D Stage" src="https://github.com/user-attachments/assets/edac8b56-9441-4c9d-b129-969a988524d2" />


- **Fights on the Link screen (BATTLE SCREEN):** when a fight starts, the Link screen shows both fighters with HP,
  weapons, hit, damage and crit, then each blow as it lands and what a level-up raised. It never shows a result before
  the game does.

<img width="540" height="604" alt="04 Level Up on Both Screens" src="https://github.com/user-attachments/assets/498bad31-99fa-4629-9843-1283231416fd" />


- **Light, lava and water (HD-2D EFFECTS):** lava glows and flows and lights the rock beside it, and water moves, with
  foam along the shore and the board reflected in it. Sunlight and shadows, fog, bloom, soft focus, particles, and colour
  and vignette go over the 3D view, each with its own switch (CHOOSE EFFECTS).

<img width="540" height="604" alt="05 Lava Glows and Water Moves" src="https://github.com/user-attachments/assets/c43f13fb-c657-4d1c-bf68-a261cf4a0ef9" />


- **Every unit's sheet and growth rates (UNITS):** allies, enemies and others, with level and HP. Tap one for its
  portrait, stats with their caps, attack, hit, avoid and crit, items, weapon ranks and supports. On your own units,
  GROWTHS swaps the stats for each one's growth rates, as bars, and stays on as the arrows take you to the next unit.

<img width="540" height="604" alt="06 Every Unit&#39;s Growth Rates" src="https://github.com/user-attachments/assets/cc3c0675-cc91-414a-b2f2-147b60be73a5" />


- **The convoy (CONVOY):** everything in it, with a filter for each kind of weapon, or PARTY for what each unit
  carries. Tap an item for its numbers and the game's own description.

<img width="540" height="604" alt="07 Convoy and Party" src="https://github.com/user-attachments/assets/7936de7f-9ef1-4785-9130-3311013e5f32" />


- **The log (LOG):** DIALOGUE writes each scene down as it's said, with the speakers' portraits. SUPPORTS shows every
  pair's progress and who's ready to talk (only units already in your army). RECORDS has play time, each unit's battles,
  wins and EXP, and each chapter's turns. FIGHTS lists your past fights blow by blow.

<img width="540" height="604" alt="08 Story and Supports in the Log" src="https://github.com/user-attachments/assets/26e82ad7-2626-47ef-9acb-21ab237f437e" />


- **Rewind (REWIND):** hold L3 and X to go back, up to about eight minutes of play.

<img width="540" height="604" alt="09 Rewind Any Mistake" src="https://github.com/user-attachments/assets/138d084c-de8f-4b2c-b51d-f4d97f872829" />


- **One screen (SINGLE SCREEN):** the game fills the screen and the Link screen slides in over it as a panel. With
  SCREEN LAYOUT on AUTO, the app picks this by itself on a one-screen device.

<img width="540" height="604" alt="10 One Screen, the Link Slides In" src="https://github.com/user-attachments/assets/a25692d1-38a0-4b98-abd5-4b0b40ac112f" />


- **End report:** when the credits roll, the Link screen shows your play time, mode, chapters, turns, battles, wins,
  route and most valuable unit. Tap the field and it fills the screen to sign with your finger. SAVE keeps the card in
  LOG > RECORDS and under SIGNED CARDS (the pause menu, and the launcher's SETTINGS). On one screen, once it's saved, the
  card shrinks to a small box beside the credits; tap it for the whole card.

<img width="540" height="604" alt="11 Finish It and Sign Your Run" src="https://github.com/user-attachments/assets/9146428c-752e-4551-b0b9-762ecd2f7bab" />


- **Save states (SAVE STATES):** four slots, each with a picture and the time, plus a quick save and CONTINUE.
- **Fast forward:** let go of L3 on its own, or press L3 + R1; again for normal speed.
- **Your own buttons (CONTROLLER BUTTONS):** every function on any button, plus combos with one COMBO KEY.
- **Saves in and out (SAVE FILE):** bring in a save from RetroArch or another emulator, or take yours out.
- **The launcher:** the Tower of Valni in GBA-style pixels, drawn for this app, with the game's own title theme, which
  the app records from your game file (MENU MUSIC turns it off).
- **Tours:** the launcher and the Link screen each show a short tour the first time, saying what each part does. APP
  TOUR (SETTINGS > SYSTEM, from the launcher, and the Link screen's OPTIONS) shows them again.
- **RetroAchievements (softcore):** log in with your RetroAchievements.org account and earn *The Sacred Stones*'
  achievements as you play (with the European game). ACHIEVEMENTS lists the whole set with badges, points, what you have
  and how far along the counted ones are.

## What you need
- **Android 6.0 or newer**, 64-bit (arm64-v8a).
- **Two screens or one.** Two show the full layout. On one, the Link screen slides in over the game (see Screens).
  Played on the Retroid Pocket Duo, the Konkr Pocket Advance and the AYANEO Pocket S.
- **Your own *Fire Emblem: The Sacred Stones* game file**, a plain `.gba` file, not zipped:
  - Europe (English, French, German, Spanish, Italian), 32 MB: CRC32 `B3005195`, SHA-1
    `51b166dcca231369d7f98000766746dd4b98839c`;
  - or North America, 16 MB: CRC32 `A47246AE`, SHA-1 `c25b145e37456171ada4b0d440bf88a19f4d509f`.

  The app checks the file when you pick it. Any other file is refused while you have one of these two (NOT SACRED
  STONES. ROM KEPT). As your first file it starts, but the launcher shows UNKNOWN ROM, and the Link screen and 3D are
  made for these two only. Each version keeps its own saves.
- **RetroAchievements (softcore):** SETTINGS > RETROACHIEVEMENTS, off at first. Turn it on and LOG IN with your
  RetroAchievements.org account (it needs an internet connection). The set is for the European game; with the North
  American one RetroAchievements has no tested set yet, and the app says so. Unlocks show as cards over the game.
- Nothing else: on its first start the app reads the title screen and the game's font from your game file (about a
  second), then records the title theme in the background. Your save isn't touched.

## Install
1. Download `Fire.Emblem.Dual.0.91.apk` from the Assets of the latest release: <https://github.com/Nihilspire/Sacred-Stones-DUAL/releases/latest>
2. Open it on the device. The first time, Android asks you to allow installs from the app you opened it with (your
   browser or file manager).
3. Start **Fire Emblem Dual** and choose **PICK ROM**, then pick your game file. The app keeps its own copy, so the file
   can stay where it is.
4. Choose **START GAME**.
5. For the 3D battlefield, press R3, or turn on 3D ON GAME SCREEN in the Link screen's OPTIONS (the gear) or in
   SETTINGS > PICTURE > 3D BATTLEFIELD.

**Updating:** install the new APK over the old one. Your saves stay.

**Uninstalling deletes your saves, save states and signed cards.** Take your save out first with SETTINGS > SAVE FILE >
EXPORT SAVE.

## Screens
SETTINGS > PICTURE > SCREEN LAYOUT. AUTO is the default, and changes by itself when a display is plugged in or out, or a
Surface Duo is opened or closed.

| SCREEN LAYOUT | Main screen | Second screen |
|---|---|---|
| **AUTO** | The game | The Link screen. With no second screen, the same as SINGLE SCREEN |
| **SECOND SCREEN** | The game | The Link screen |
| **SINGLE SCREEN** | The game fills it; the Link screen slides in over it as a panel (the arrow at the right edge, the pause menu's LINK PANEL, or F4 on a keyboard) | Not used |

The rest is in SETTINGS > LINK PANEL, with AUTO or SECOND SCREEN:
- **SPLIT** (AUTO, OFF, SIDE BY SIDE, TOP + BOTTOM) and **HINGE GAP** divide one tall or spanned screen in two.
- **SWAP SCREENS** puts the game on the other screen.
- **LINK SIDE PANEL** puts the Link screen beside the game on one wide screen.
- **SECOND DISPLAY** (on by default) puts the Link screen on a second display when one is connected.
- With SECOND SCREEN on one screen and none of these, the pause menu's LINK PANEL opens the Link screen over the game.

**To play without the Link screen,** turn **LINK PANEL** off there. On one screen the game then has all of it; a second
screen shows only the game's logo, dimmed. While it's off the Link screen keeps no log, and an ending you play through
leaves no card to sign.

## Controls
Face buttons are named by position, as on a Nintendo-style pad: B is the bottom one, A the right, Y the left, X the top.

| Button | Does |
|---|---|
| D-pad | D-pad |
| B / A | B / A |
| Y / X | Turbo B / turbo A |
| L1 / R1 | L / R |
| Select, Start | Select, Start |
| L2 / R2 | Quick save / quick load |
| L3 | Fast forward on or off (when let go), and the COMBO KEY while held |
| L3 + L1 / L3 + L2 | Save to slot 1 / load slot 1 |
| L3 + X (hold) | Rewind |
| L3 + R1 | Fast forward on / off |
| R3 | 3D view on or off |
| Right stick | Turn the 3D view |
| Mode, Back, or Select + Start | Pause menu. If the Link panel is open over the game, the first press shuts it |

Every function, the COMBO KEY and each combo can be changed in SETTINGS > CONTROLLER BUTTONS: pick a row, then press its
new button; a button already in use swaps with it. Back can't be changed. RESET TO DEFAULT puts the table above back. On
a device without buttons an on-screen TOUCH PAD appears (SETTINGS > GAMEPLAY: TOUCH PAD AUTO, ON or OFF, and PAD
OPACITY).

**Touch:** a finger swiped across the game screen turns the 3D view, as the right stick does; on the touch pad, swipe
from anywhere that isn't one of its buttons.

**Keyboard:** Z / X are B / A, A / S are L / R, Enter is Start, right Shift is Select, Esc the pause menu, Tab fast
forward, F5 / F7 quick save / load, F2 the 3D view, F3 the next 3D camera, F4 the Link panel, Page Up / Page Down zoom
the 3D view.

## The Link screen
Tap a tab at the bottom to switch:
- **MAP:** the whole battlefield, live. On a wide screen the goal and each side's count are beside it (tap a count for
  that side's list). Tap a unit for its card, and the card for its sheet. DANGER, and ZOOM or WHOLE.
- **UNITS:** allies, enemies and others. Tap one for its sheet, with STATS and GROWTHS side by side on your own units';
  the arrows go to the next unit.
- **CONVOY:** everything in it, by weapon kind, or PARTY for what each unit carries.
- **LOG:** DIALOGUE, SUPPORTS, RECORDS and FIGHTS.

The header shows the chapter, its goal (on MAP it's beside the map), the turn and your gold. The gear at its right end
opens **OPTIONS** (see Default Settings); tap it again, or Back, to return. Outside a battle, and once a chapter is won, the
Link screen shows the game's logo, dimmed; the tabs come back on the tab you left when the next battle starts. A fight
takes over the whole Link screen and goes away by itself after the fight, or when tapped.

## Default Settings
- **PICTURE:** SCREEN LAYOUT (AUTO), 3D BATTLEFIELD, SHAPE (3:2, or STRETCH), INTEGER SCALE (OFF), BORDERS (ON), GBA LCD
  COLOURS (OFF), FRAME BLEND (OFF).
- **PICTURE > 3D BATTLEFIELD:** 3D ON GAME SCREEN (OFF), CAMERA (TILT; DIORAMA, LOW, FAR, HERO), BATTLES IN 3D (ON),
  FRAME THE 3:2 PICTURE (OFF), HD-2D EFFECTS (ON), and under CHOOSE EFFECTS, each ON: SUNLIGHT AND SHADOWS, FOG, BLOOM,
  SOFT FOCUS, PARTICLES, COLOUR AND VIGNETTE, and WATER AND LAVA (FULL; NO REFLECTIONS or OFF).
- **GAMEPLAY:** REWIND (ON), GAME SOUND (ON), MENU MUSIC (TITLE THEME), TOUCH PAD (AUTO), PAD OPACITY
  (70%).
- **LINK PANEL:** LINK PANEL (ON), SPLIT (AUTO), HINGE GAP (with a split), SWAP SCREENS (OFF), LINK SIDE PANEL (OFF),
  SECOND DISPLAY (ON).
- **CONTROLLER BUTTONS:** every function, the COMBO KEY and each combo (see Controls).
- **RETROACHIEVEMENTS** (OFF): softcore only. ON / OFF, LOG IN or LOG OUT, and ACHIEVEMENTS once the set is loaded.
- **SAVE FILE** (from the launcher): IMPORT SAVE, EXPORT SAVE, and PUT BACK THE OLD SAVE after an import.
- **SIGNED CARDS** (once you've signed one; in a game it's in the pause menu): your end reports, one at a time. DELETE
  asks first, and a deleted card can't be brought back.
- **SYSTEM:** SKIP LAUNCHER (OFF), SHOW FPS (OFF), and from the launcher APP TOUR and CAPTURE TITLE AGAIN (the logo and
  the music).
- **On the Link screen (the gear):** SAVE STATES, 3D ON GAME SCREEN, CAMERA, BATTLES IN 3D, HD-2D EFFECTS, BATTLE
  SCREEN (ON), DANGER ZONES ON MAP (OFF), SEE THROUGH FOG (OFF), CLEAR DIALOGUE LOG, CLEAR FIGHT LOG, PAUSE MENU, APP
  TOUR.

Each setting is one button reading NAME: VALUE; A or a tap moves it on, left and right go back and forth. A blue line
says what the one under the cursor does.

## Saves
- **The game's own save** is kept in the app, the same 32 KB battery save other emulators write, and written when you
  pause, quit or leave the app.
- **CONTINUE** starts where you left off: the app keeps your place when you leave the game. START GAME then asks first
  (SURE?, press it again), since that place is left behind; your game's own saves stay.
- **SAVE STATES** (the launcher, the pause menu, the Link screen's gear): four slots, each with a picture and the time.
  SAVE over a used slot and LOAD take a second tap (SURE?).
- **Quick save and load** (L2 / R2) use a separate slot. **L3 + L1 / L3 + L2** save and load slot 1.
- **REWIND** goes back through what you played since the last load.
- **IMPORT SAVE** (SETTINGS > SAVE FILE, from the launcher) brings in a save from RetroArch or another emulator (`.srm`
  or `.sav`). The app first boots it in the game and takes it only if the game accepts it. Your current save and your
  save states are set aside. If RetroArch says the file is compressed, turn off its SaveRAM Compression setting and save
  again.
- **PUT BACK THE OLD SAVE** (the same page, after an import) brings back the save and save states the import set aside,
  and sets aside the ones in use. Press it again and they swap back.
- **EXPORT SAVE** (the same page): your save as a `.srm` named after your game file, for RetroArch or another emulator.
- **Pause menu:** RESUME, LINK PANEL (when the Link screen isn't on a screen of its own), SAVE STATES, ACHIEVEMENTS
  (while a set is loaded), SIGNED CARDS (once there's one), SETTINGS, QUIT TO TITLE. In a battle its last line says the
  chapter, the turn and your play time. To reset, use the game's own A + B + START + SELECT.

## RetroAchievements and your data
- **Your password** is typed into the app's own box and sent once, over HTTPS, to retroachievements.org. The app keeps
  only the login token it gets back. LOG OUT forgets it.
- **What's sent to retroachievements.org:** your user name and token, the game's fingerprint (a hash of the ROM, not the
  ROM), each achievement you unlock, and every couple of minutes while you play, what you're doing in the game (rich
  presence). Nothing is sent while RETROACHIEVEMENTS is OFF.
- **Pictures:** the first time the set loads, each badge and the game's icon are downloaded from
  media.retroachievements.org and kept on the device.
- Save states, rewind and fast forward all stay usable (softcore). Progress toward counted achievements is saved with
  each save state. An unlock made offline still shows, and is sent when the connection comes back.

## Known issues
- **Crashes in some fights:** a player reported them on 0.90, in certain fights and arena matches. They haven't been
  reproduced yet, so they may still be there. If it happens to you, please send the crash report (see the end of this list).
- **3D speed:** played with HD-2D EFFECTS on only on the Retroid Pocket Duo, and not measured on any handheld weaker. If play
  feels slow on yours, set WATER AND LAVA to NO REFLECTIONS first, then turn HD-2D EFFECTS off.
- **3D view:** a wall stands from where its top meets its face, so in 3D it covers fewer squares than its flat picture
  does. The squares in front of it that the game counts as wall are drawn as the wall's shadow.
- **Folding phones:** SCREEN LAYOUT's AUTO knows the fold of a Surface Duo. Another folding phone opened out counts as
  one screen: use SPLIT there.
- **Fog of war:** the Link screen hides what the fog hides, but fog changing as units move, and SEE THROUGH FOG, are
  only lightly tested.
- With the game's battle animations off (fights on the map), the Link screen's fight view is untested.
- Generic enemies have no small portrait in lists (the game has none for them); their sheets show their class's card.
- **RetroAchievements:** unlocks made offline wait in memory; if the app is closed before the connection comes back, they
  aren't sent.

Found a problem? Message on discord or put a note on the github. If the app closed by itself, it offers at its next
start to save a crash report next to your ROM (`Fire Emblem Dual crash <date>.txt`): please send that with it. It holds
the device, the settings, what the app was doing and the error, never your passwords, account names or saves.

## Source and licence
Fire Emblem Dual is free software under the GNU General Public License, version 3 (`LICENSE`).
Fire Emblem Dual is built on mGBA, under the Mozilla Public License 2.0. The source for this version is
`Fire.Emblem.Dual.0.91.source.zip`, beside the APK; its `README.md` says how to build it.

## Credits
- **Emulation:** mGBA by Vicki Pfau (endrift) and contributors, libretro port (MPL-2.0,
  <https://github.com/libretro/mgba>), with a small patch of this project's.
- **Link screen, 3D battlefield and RAM map:** this project's own work from the game's ROM and RAM.
- **Decompilation:** the fireemblem8u project (<https://github.com/FireEmblemUniverse/fireemblem8u>), read for the
  names and layout of the game's memory. None of its code is in the app.
- **RetroAchievements:** rcheevos by the RetroAchievements team (MIT, <https://github.com/RetroAchievements/rcheevos>);
  the achievement set and its pictures come from retroachievements.org. This app isn't affiliated with
  RetroAchievements.org.

*Fire Emblem* is a trademark of Nintendo. This project isn't affiliated with or endorsed by Nintendo or Intelligent
Systems.
