<a href="https://thatonedisc.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneDisc: save it, rip it, shrink it, burn it" width="100%"></a>

# ThatOneDisc

Everything you do with discs, in one free program for Windows: copy, rescue, convert, shrink, burn and test. When a scratched disc gets stuck, it shows you exactly where to wipe.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc-Setup.exe)** · [Wipe a disc in your browser](https://thatonedisc.lunarwerx.com/#try)

Free, at home and at work, for Windows 10 and 11. Also as [one single file](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc.exe).

[All 49 features](#everything-it-does) · [Scratched discs](#the-place-to-wipe) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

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
<tr><td valign="top" width="33%"><h4>Scratched discs</h4><ul><li>Shows where to wipe</li><li>Reads bad spots again and again</li><li>Builds one good copy from bad reads</li><li>Checks every join</li><li>Mends sound with CUETools data</li><li>Goes on where it stopped</li><li>Smooths over gaps in a second copy</li></ul></td><td valign="top" width="33%"><h4>Music CDs</h4><ul><li>Exact FLAC copies</li><li>Names from the CD, MusicBrainz or GnuDB</li><li>Covers and tags</li><li>Even loudness (ReplayGain)</li><li>Compares with AccurateRip and CUETools</li></ul></td><td valign="top" width="33%"><h4>Audiobooks</h4><ul><li>Many CDs, one file with chapters (ffmpeg)</li><li>Titles and covers from Open Library</li><li>Recognizes a book by listening (Whisper)</li><li>Recordings from Archive.org (ffmpeg)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Films</h4><ul><li>DVD to MKV, no quality lost</li><li>Blu-ray folders and images to MKV</li><li>Keeps chapters, subtitles, all sound</li><li>Tells films from episodes</li><li>Names for Plex</li><li>Shrinks to the size you pick (ffmpeg)</li><li>MKV, MP4 or an image to burn (ffmpeg)</li></ul></td><td valign="top" width="33%"><h4>Disc images</h4><ul><li>Any disc as one ISO</li><li>A folder as ISO, also one a PC starts from</li><li>Take files out</li><li>Turns BIN/CUE, NRG, MDF, IMG into ISO</li><li>Opens as a drive in Windows</li><li>Cuts into parts, joins again</li><li>Checks Redump, No-Intro and TOSEC lists</li></ul></td><td valign="top" width="33%"><h4>Burning</h4><ul><li>Images, folders, music CDs</li><li>Dry run first</li><li>Compares afterwards</li><li>Empties rewritable discs</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Drives</h4><ul><li>Speed from start to end</li><li>Seek time</li><li>A map of weak spots</li><li>Finds your best drive</li><li>Several drives at once</li></ul></td><td valign="top" width="33%"><h4>Your collection</h4><ul><li>Shows missing discs</li><li>Shows discs that need a wipe</li><li>Knows what you copied before</li><li>Paste a wish list</li></ul></td><td valign="top" width="33%"><h4>By itself</h4><ul><li>Starts when a disc goes in</li><li>A small window in the corner</li><li>30+ tools for AI assistants</li><li>A command for scripts: t1d</li><li>Setup or single file</li><li>Updates itself</li></ul></td></tr>
</table>

(ffmpeg) and (Whisper) mean that it uses [that free program](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use). Burning is new and untested on a real burner: try a cheap disc first.

### The place to wipe

<img src="assets/screenshots/wipe.webp" alt="The small window: Clean it, then put it back. One spot, 1/4 inch in from the outer edge. Look for a mark up to 5/8 inch long" width="430">

| | Before the wipe | After it |
| --- | --- | --- |
| First CD | 67 damaged spots back in 14 minutes | 87 more in 68 seconds |
| Second CD | About 6 minutes of sound missing | All of it back in 4 minutes |

### What is still missing

<img src="assets/screenshots/my-discs.webp" alt="The My discs page: sets with every disc as a numbered square, green when copied, orange when it wants cleaning, grey when missing" width="100%">

## Questions

<details>
<summary><b>Which PCs and drives?</b></summary>

Windows 10 or 11, 64-bit, and any CD or DVD drive. Tested so far with an LG and an HP on USB. [Tell us how yours does](https://github.com/LunarWerxs/ThatOneDisc/issues).

</details>

<details>
<summary><b>Does it need other programs?</b></summary>

Only for extras: ffmpeg for one-file audiobooks and smaller films, Whisper to recognize a book, MakeMKV for protected DVDs. [Where to put them](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use)

</details>

<details>
<summary><b>Does it do Blu-rays?</b></summary>

Folders and images, yes. A real Blu-ray drive is untested. HDR10 stays, Dolby Vision becomes HDR10, and 3D becomes flat.

</details>

<details>
<summary><b>What if wiping does not help?</b></summary>

Rubbing alcohol, then plastic polish on that one spot. Everything already read stays saved.

</details>

<details>
<summary><b>How sure is it that a copy is good?</b></summary>

A spot counts as damaged until it is sure. Some drives cannot report errors, and then it says so. Tracks can sit a few samples off from a copy made by Exact Audio Copy.

</details>

<details>
<summary><b>Why does Windows warn me?</b></summary>

It does that with new programs. Choose **More info**, then **Run anyway**. It is signed by LUNARWERX LLC.

</details>

<details>
<summary><b>Where do my copies go?</b></summary>

To `%LOCALAPPDATA%\ThatOneDisc\rips`, or the folder you pick in **Settings**. A folder called `data` beside the single file keeps everything there.

</details>

<details>
<summary><b>What does it cost?</b></summary>

Nothing. After 30 days it asks once for a free account.

</details>

<details>
<summary><b>What does it send?</b></summary>

No statistics. It asks for updates and disc names, and sends track positions to look up repair data for a badly scratched CD.

</details>

## Ideas and trouble

Tell us what you want from it, or which disc will not come right, on the [Issues tab](https://github.com/LunarWerxs/ThatOneDisc/issues) or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use](https://thatonedisc.lunarwerx.com/terms/)

<div align="center">

[thatonedisc.lunarwerx.com](https://thatonedisc.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
