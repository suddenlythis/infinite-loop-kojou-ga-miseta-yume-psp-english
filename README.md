# Infinite Loop: Kojou ga Miseta Yume (PSP) English translation v1.0.1

An unofficial fan translation patch for **Infinite Loop: The Dream Shown by the Old Castle** (Infinite Loop: Kojou ga Miseta Yume) (インフィニットループ 古城が見せた夢).
It contains only the changes to the game's disc image, not the game. You need your own disc image
of **Infinite Loop - Kojou ga Miseta Yume (Japan)** (ULJS-00144), the Redump version.

Infinite Loop is a mystery adventure from Nippon Ichi Software, set in an old castle. You play a dead
prince who possesses the living, listens to them and sends them dreams, and lives the same days over
and over to change what happens.

Prince William of Rizeburg dies the night before his coronation. As a ghost he possesses the people
around him, listens to them, sends dreams to sleepers, and lives the same days over and over, trying
to stop the deaths and find out who brought the Reaper back.

**[Download the patch (v1.0.1)](https://github.com/suddenlythis/infinite-loop-kojou-ga-miseta-yume-psp-english/releases/tag/v1.0.1)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen: Infinite Loop, The Dream Shown by the Old Castle">
</p>

## Progress

Version 1.0.1: the whole game in English, from the story, the keywords and the database to the menus and the pictures with text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font in the dialogue, the narration, the menus and the database |
| Story | Done | Every scene and every loop, the dreams and the ending |
| Keywords | Done | Every keyword, the Keyword List, the Timetable and the Candle List |
| Database | Done | All entries of the Noble Society Database, with their titles |
| Menus and system text | Done | Title menu, in-game menu, Options, Extras, save and load, save descriptions, memory stick messages |
| Pictures with text | Done | The title logo, the menus, the day labels, the database titles, the save icons and the CG Gallery |
| Tested on | PPSSPP | |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

<p align="center">
  <a href="screenshots/cover.png"><img src="screenshots/cover.png" width="260" alt="The cover of Infinite Loop: Kojou ga Miseta Yume (PSP, Japan)"></a>
</p>

| | |
|---|---|
| Released | 24 July 2008, Japan only (budget "The Best" edition 25 June 2009) |
| Genre | Mystery adventure |
| Players | 1 |
| Publisher | Nippon Ichi Software |
| Developer | Nippon Ichi Software |
| Scenario | Edge Works |
| Producer | Sohei Niikawa |
| Sound producer | Yasunori Mitsuda |
| Platform | PSP, one UMD |
| Product code | ULJS-00144 |

It was never released outside Japan.

**The story.** The kingdom of Rizeburg is a quiet frontier land around an old castle. The King has
died, and his heir William is to be crowned and to marry Celes, the princess of the neighbouring
kingdom. Then people in the castle start to die, each with a face twisted in terror and not a mark on
them. On the night before his coronation William dies too. He wakes as a ghost, and the same days
begin again.

**Possession.** William cannot speak to the living. He possesses one person at a time, sees the
castle through their eyes, follows them through the day, and learns keywords from what they say and
do.

**Dreams.** At night he sends those keywords into the dreams of sleepers, to change what they do the
next day.

**Timetable and candles.** The Timetable shows who is where at each hour, and the Candle List lets you
light or snuff the candles of fate to change what happens.

**The people.** Vine, William's little sister, who talks about herself by name. Celes, his gentle
betrothed. Aisha and Mary, the maids. Grant, a duke of an old house. Nelz, the chancellor. Jimmy, the
young guard. Lukes, the merchant. Perite, the priest. And Tatiana, the old fortune teller, the only
one who can see William.

## Screenshots

<p align="center">
  <img src="screenshots/eve_animated.webp" alt="The night before the coronation: Vine visits her brother, then Celes arrives">
</p>

| | |
|---|---|
| ![The prologue: 'Every one of the dead wore a face twisted in terror.'](screenshots/02_prologue.png) | ![Vine: 'Huh? Her? No! Vine is NOT standing next to that woman!'](screenshots/03_vine_celes.png) |
| ![Celes: 'Once you and I are... um... m-married, she and I will be sisters, won't we?'](screenshots/04_celes.png) | ![Possession: press L or R to move behind the person to the left or right](screenshots/05_possess.png) |
| ![Midnight: choosing a keyword to plant in Vine's dream](screenshots/06_midnight.png) | ![The Timetable: who is where at each hour, and the events of each day](screenshots/07_timetable.png) |
| ![Jimmy: 'Princess... and Lady Celes, too. Good morning.'](screenshots/08_jimmy.png) | ![The menu: Save, Load, Keyword List, Timetable, Candle List, Database and Options](screenshots/09_menu.png) |
| ![Options: volume, text speed, skipping and the shortcut keys](screenshots/10_options.png) | ![The CG Gallery, with the pictures still to unlock](screenshots/11_gallery.png) |

## How to Patch

Short version: patch your `Infinite Loop - Kojou ga Miseta Yume (Japan).iso` with the `.xdelta`
file, save the result as `Infinite Loop (English).iso`, and open it in your emulator.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game
fresh instead.

## About this translation

**Names.** Vine's real name is Vanessa and Celes's is Celestia, and the English uses them where the
Japanese does.

## What is in English

- The whole story: every scene and every loop, the dreams and the ending.
- Every keyword, the Keyword List, the Timetable and the Candle List.
- The Noble Society Database, all entries with their titles.
- The title menu, the in-game menu, Options, the Extras (CG Gallery and Music Room), save and load,
  the save descriptions and the memory stick messages.
- Pictures with text: the title logo (redrawn in English and animated), the menus, the day labels (Eve, Past and the days), the
  database titles, the save icons and the CG Gallery.
- The PSP menu: the game's title, icon and background picture.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font, and the code that draws it in the dialogue, the narration, the menus,
  the database and the save descriptions. The English letters are drawn from Roboto Condensed Bold,
  with a clean drop shadow.
- The database pages draw each line as English text, so the words are spaced normally, and the
  lines no longer turn dark as they scroll in and out at the top and bottom of the page.
- The save details show the whole last line spoken, not only its first letter.
- "Day N" in front of the day counter, and "Day 3: Night" in the Timetable.
- The room names in the Timetable are fitted to its column, so none of them is cut off.
- The title logo was redrawn in English in the style of the original. It keeps the original's
  animation on the title screen: the swirl sweeps in, the sparkles and the shine pass over the
  letters, and the logo settles over the castle.
- The title screen has the English credit after the copyright line.
- The button of the PSP's autosave notice reads OK.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- The Nippon Ichi Software logo, which is the company's trademark.

## Known issues

- A save made with the Japanese game keeps its Japanese description in the save list. It loads
  normally.

If you find a problem, please open an issue and say on which day and in which scene it happened.

## Technical

- The patch changes one file, the disc image's `.iso`. The patched image is 937,535,488 bytes, a
  little larger than the original, because one of the game's data files grew.
- The patch is made against the image with the checksum in [INSTALL.md](INSTALL.md) and will not
  apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so boot the game
  fresh after patching. Saves on the memory stick work.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0.1 | 2026-12-22 | Fixed the Backlog. Its English text was spaced a whole Japanese character apart and ran off the right edge of the screen. |
| v1.0 | 2026-12-21 | First release. The whole game, story, keywords, database, menus and pictures with text. |

---

This is an unofficial, non-commercial fan work. Infinite Loop and everything in it belong to their
owners. The patch contains no game data that can be used without an original disc image.
