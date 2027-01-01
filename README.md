<a href="https://thatonedisc.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneDisc: save it, rip it, shrink it, burn it" width="100%"></a>

# ThatOneDisc

Everything you do with discs, in one program for Windows: copy, rescue, convert, shrink, burn and test. When a scratched disc gets stuck, it shows you exactly where to wipe.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc-Setup.exe)** · [Wipe a disc in your browser](https://thatonedisc.lunarwerx.com/#try)

Free at home, for Windows 10 and 11. Also as [one single file](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc.exe).

[All 53 features](#everything-it-does) · [Scratched discs](#the-place-to-wipe) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/live.webp" alt="The ThatOneDisc window: a CD in the drive with 179 of 240 damaged spots recovered, and two other discs with the place to wipe drawn on them" width="100%">

## What goes in, and what comes out

| You have | You get |
| --- | --- |
| A music CD | FLAC files, with names, tags and cover once you look the CD up |
| An audiobook on 7 CDs | One `.m4a` with chapters |
| A home DVD | An `.mkv` without losing quality, or the whole disc as an `.iso` |
| A Blu-ray folder or image | An `.mkv`, with HDR10 if the film has it |
| A film that is too big | A smaller `.mkv` or `.mp4`, for a DVD, a Blu-ray or a size you pick |
| `.bin/.cue`, `.nrg`, `.mdf`, `.img` | An `.iso` that everything opens |
| A folder on your PC | An `.iso`, or a burned disc |
| FLAC, MP3, M4A or WAV files | A music CD for the car |
| A link to a recording on Archive.org | One audiobook with chapters |
| A drive or disc you do not trust | Its speed from start to end, and a map of the weak spots |

## Everything it does

<table>
<tr><td valign="top" width="33%"><h4>Scratched discs</h4>Gets back what a scratched disc still holds.<ul><li>Shows you where to wipe</li><li>Retries bad spots, again and again</li><li>Joins bad reads into one good copy</li><li>Checks that the pieces fit</li><li>Repairs sound from an online database</li><li>Picks up where it stopped</li><li>Can smooth over gaps that are left</li></ul></td><td valign="top" width="33%"><h4>Music CDs</h4>Exact files, with names and covers.<ul><li>Exact copies as FLAC</li><li>Finds album and track names</li><li>Adds covers and tags</li><li>Same loudness on every album</li><li>Compares with other people’s copies</li><li>Small copies for your phone (ffmpeg, Plus)</li></ul></td><td valign="top" width="33%"><h4>Audiobooks</h4>A pile of CDs becomes one file.<ul><li>All CDs in one file, with chapters (ffmpeg)</li><li>Finds the title and cover</li><li>Recognizes the book by listening (Whisper)</li><li>Free recordings from Archive.org (ffmpeg)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Films</h4>The film from your disc, at full quality.<ul><li>DVD to MKV</li><li>Blu-ray folders and images to MKV</li><li>Keeps chapters, subtitles and sound tracks</li><li>Tells films from episodes</li><li>Names files for Plex</li><li>Makes a film smaller (ffmpeg)</li><li>Saves as MKV, MP4 or a disc image (ffmpeg)</li><li>Every copied film becomes an MKV by itself (Plus)</li></ul></td><td valign="top" width="33%"><h4>Disc images</h4>A whole disc as one file.<ul><li>A disc to ISO</li><li>A folder to ISO, bootable too</li><li>Takes files out</li><li>Converts BIN, NRG, MDF and IMG</li><li>Opens as a drive in Windows</li><li>Splits and joins</li><li>Checks Redump, No-Intro and TOSEC lists</li></ul></td><td valign="top" width="33%"><h4>Burning</h4>Puts it back on a disc.<ul><li>Images, folders and music CDs</li><li>Test run first</li><li>Checks the burned disc</li><li>Erases rewritable discs</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Drive tests</h4>Is it the disc, or the drive?<ul><li>Reading speed</li><li>Seek speed</li><li>Map of weak spots</li><li>Finds your best drive</li><li>Several drives at once</li></ul></td><td valign="top" width="33%"><h4>Your collection</h4>Knows what you have, and what is missing.<ul><li>Shows missing discs</li><li>Shows discs to clean</li><li>Knows what you already copied</li><li>Keeps your wish list</li><li>A checked second copy on another drive (Plus)</li><li>A list of every disc, with checksums (Work)</li></ul></td><td valign="top" width="33%"><h4>Automatic</h4>Put a disc in. It does the rest.<ul><li>Starts when a disc goes in</li><li>Small window in the corner</li><li>AI assistants can run it</li><li>Works in scripts</li><li>Runs without installing</li><li>Updates itself</li></ul></td></tr>
</table>

Plus and Work are [paid](#plans), the rest is free at home. (ffmpeg) and (Whisper) mean that it uses [that free program](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use). Burning is new and untested on a real burner: try a cheap disc first.

### The place to wipe

<img src="assets/screenshots/wipe.webp" alt="The small window: Clean it, then put it back. One spot, 1/4 inch in from the outer edge. Look for a mark up to 5/8 inch long" width="430">

| | Before the wipe | After it |
| --- | --- | --- |
| First CD | 67 damaged spots back in 14 minutes | 87 more in 68 seconds |
| Second CD | About 6 minutes of sound missing | All of it back in 4 minutes |

### What is still missing

<img src="assets/screenshots/my-discs.webp" alt="The My discs page: sets with every disc as a numbered square, green when copied, orange when it wants cleaning, grey when missing" width="100%">

## Questions

**Which PCs?** Windows 10 and 11, 64-bit.

**Real Blu-ray drives?** Not tested yet. Folders and images work.

**Protected DVDs?** Through [MakeMKV](https://www.makemkv.com/), if you have it.

**Windows warns me?** It is new. Choose More info, then Run anyway.

**Where are my copies?** In `%LOCALAPPDATA%\ThatOneDisc\rips`, or the folder you pick in **Settings**.

**An account?** Free, and it asks once after 30 days.

## Plans

| | Price | For |
| --- | --- | --- |
| **Free** | $0 | Yourself, at home |
| **Plus** | $2 a month or $20 a year | An MKV of every film, phone copies of music CDs and a checked second copy, all by themselves |
| **Work** | $5 a month or $50 a year for each PC | Any use at work. Plus, and a list of every disc with checksums |

Try Plus for 14 days and Work for 30. Both are in the program, under **Settings › Plan**.

## Ideas and trouble

Tell us what you want from it, or which disc will not come right, on the [Issues tab](https://github.com/LunarWerxs/ThatOneDisc/issues) or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use](https://thatonedisc.lunarwerx.com/terms/)

<div align="center">

[thatonedisc.lunarwerx.com](https://thatonedisc.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
