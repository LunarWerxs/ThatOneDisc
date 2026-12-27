<a href="https://thatonedisc.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneDisc: save it, rip it, shrink it, burn it" width="100%"></a>

# ThatOneDisc

Everything you do with discs, in one free program for Windows. It copies CDs, DVDs and data discs, turns films into MKV and a pile of CDs into one audiobook, shrinks, converts, burns and tests. And it rescues scratched discs: when one gets stuck, it shows you exactly where to wipe. Written in Rust.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc-Setup.exe)** · [Wipe a disc in your browser](https://thatonedisc.lunarwerx.com/#try)

Free, at home and at work, for Windows 10 and 11. There is also [one single file](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc.exe) that runs without installing. To hear about new versions, choose **Watch › Custom › Releases** at the top of this page.

[All 49 features](#everything-it-does) · [Scratched discs](#the-place-to-wipe) · [Protected discs](#copy-protected-discs) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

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
<tr><td valign="top" width="33%"><h4>Scratched discs</h4><ul><li>Shows where to wipe, in inches from the edge</li><li>Reads bad spots again and again, at other speeds</li><li>Builds one good copy from several bad reads</li><li>Checks the joins against the disc</li><li>Mends sound with repair data from the CUETools database</li><li>Goes on where it stopped, days later too</li><li>Saves a second copy with the gaps smoothed over</li></ul></td><td valign="top" width="33%"><h4>Music CDs</h4><ul><li>Exact copies as FLAC</li><li>Names from the CD itself, MusicBrainz or GnuDB</li><li>Covers and tags, written into the files</li><li>The same loudness for every album (ReplayGain)</li><li>Compares your copy with other people’s: AccurateRip and CUETools</li></ul></td><td valign="top" width="33%"><h4>Audiobooks</h4><ul><li>All the CDs in one file, with chapters (ffmpeg)</li><li>Titles and covers from Open Library</li><li>Listens to a disc to find out which book it is (Whisper)</li><li>Recordings from Archive.org, by their link (ffmpeg)</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Films</h4><ul><li>DVD to MKV, without losing quality</li><li>Blu-ray folders and images to MKV</li><li>Keeps chapters, subtitles and every sound track</li><li>Knows a film from a row of episodes</li><li>Names that Plex understands</li><li>Shrinks to a DVD, a Blu-ray, or a size you pick (ffmpeg)</li><li>As MKV, as MP4, or in an image to burn (ffmpeg)</li></ul></td><td valign="top" width="33%"><h4>Disc images</h4><ul><li>A whole disc as one ISO</li><li>An ISO from any folder, also one a PC starts from</li><li>Look inside, and take files out</li><li>Turns BIN/CUE, NRG, MDF and IMG into ISO</li><li>Opens one as a drive in Windows</li><li>Cuts one into parts, and joins them again</li><li>Checks it against Redump, No-Intro and TOSEC lists</li></ul></td><td valign="top" width="33%"><h4>Burning</h4><ul><li>An image, a folder, or a music CD</li><li>A dry run first, if you like</li><li>Reads the disc back afterwards and compares</li><li>Empties a disc you can use again</li></ul></td></tr>
<tr><td valign="top" width="33%"><h4>Drives</h4><ul><li>Speed, from the first inch to the last</li><li>How fast it finds a place</li><li>A map of weak spots on a disc</li><li>Which of your drives reads best</li><li>Several drives at the same time</li></ul></td><td valign="top" width="33%"><h4>Your collection</h4><ul><li>Which discs of a set are still missing</li><li>Which ones want a wipe</li><li>Knows a disc you have copied before</li><li>Paste a list of what you still want</li></ul></td><td valign="top" width="33%"><h4>By itself</h4><ul><li>Starts when you put a disc in, opens the tray when done</li><li>A small window that stays out of the way</li><li>More than 30 tools for AI assistants</li><li>A command for scripts: t1d</li><li>Installed, or as one single file</li><li>Updates itself</li></ul></td></tr>
</table>

Where it says ffmpeg or Whisper, it uses [that free program](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use) for this. Burning is new and not yet tried with a real burner, so take a cheap disc first and [tell us how it went](https://github.com/LunarWerxs/ThatOneDisc/issues).

### The place to wipe

<img src="assets/screenshots/wipe.webp" alt="The small window: Clean it, then put it back. One spot, 1/4 inch in from the outer edge. Look for a mark up to 5/8 inch long" width="430">

This matters more than any trick. Measured on two scratched CDs:

| | Before the wipe | After it |
| --- | --- | --- |
| First CD | 67 damaged spots back in 14 minutes | 87 more in 68 seconds |
| Second CD | About 6 minutes of sound missing | All of it back in 4 minutes |

### What is still missing

<img src="assets/screenshots/my-discs.webp" alt="The My discs page: sets with every disc as a numbered square, green when copied, orange when it wants cleaning, grey when missing" width="100%">

## Copy-protected discs

ThatOneDisc has no code and no keys for breaking copy protection. Most bought DVDs and nearly all Blu-rays are protected.

Put a protected DVD in and it is handed over to [MakeMKV](https://www.makemkv.com/), if you have that. If not, ThatOneDisc tells you that the DVD is protected, and stops.

Copy only what you have the right to copy. That depends on the disc and on where you live, and it is up to you.

## Questions

<details>
<summary><b>Does it need other programs?</b></summary>

Not for copying, MKV files, disc images, burning or testing. Two extras do need one: **ffmpeg** joins the CDs of an audiobook into one file and makes films smaller, and **Whisper** listens to a disc to find out which book it is. ThatOneDisc does not fetch them for you. [Where to put them](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use)

</details>

<details>
<summary><b>What if wiping does not help?</b></summary>

It says so and names the next thing to try: rubbing alcohol, then plastic polish on that one spot. Some scratches are too deep. You keep everything that was read, and you can save a second copy with the gaps smoothed over.

</details>

<details>
<summary><b>How sure is it that a copy is good?</b></summary>

It counts a spot as damaged as long as it is not sure, and says so. It finds the kinds of wrong sound we know of, which may not be all. Some drives cannot report errors at all. Then it says that nobody can tell, and that drive is no use for saving a damaged CD.

The tracks of an audio CD can sit a few samples off from a copy made by Exact Audio Copy.

</details>

<details>
<summary><b>Does it name my music CDs?</b></summary>

If the CD carries its own titles, it uses them. Many do not. Then you look the CD up yourself, in the window or with `t1d lookup`. For a shelf of clean music CDs, dBpoweramp or Exact Audio Copy are handier.

</details>

<details>
<summary><b>Does it copy Blu-rays?</b></summary>

It makes MKV files from unprotected Blu-ray images and folders. HDR10 stays in. A Dolby Vision film keeps its HDR10 picture, and a 3D film becomes a flat one. It has not been tested with a Blu-ray in a real drive yet, so do not count on that.

</details>

<details>
<summary><b>Which systems will it run on?</b></summary>

Windows 10 and 11, 64-bit. There is no version for Windows on Arm yet. It is made for any CD or DVD drive that Windows sees. So far it has been tested with two USB drives, an LG and an HP, so [tell us how yours does](https://github.com/LunarWerxs/ThatOneDisc/issues).

</details>

<details>
<summary><b>Windows says it does not know this program. Now what?</b></summary>

That happens with new programs, also when they are signed as this one is (by LUNARWERX LLC). Choose **More info**, then **Run anyway**.

</details>

<details>
<summary><b>What does it cost?</b></summary>

Nothing, at home and at work. After 30 days it asks once for a free account.

</details>

<details>
<summary><b>Where do my copies go?</b></summary>

To `%LOCALAPPDATA%\ThatOneDisc\rips`, until you choose another folder in **Settings**. To keep everything next to the single file instead, make a folder called `data` beside it.

</details>

<details>
<summary><b>What does it send over the internet?</b></summary>

No statistics about you. It asks GitHub once a day for a new version, a book catalog for titles, and music and film catalogs when you look something up. When a scratched CD cannot be read well in any other way, it asks a public database of CD checksums and sends only where the tracks start. If you make the free account, it signs you in.

</details>

## Ideas and trouble

Tell us what you want from it, or which disc will not come right, on the [Issues tab](https://github.com/LunarWerxs/ThatOneDisc/issues) or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use](https://thatonedisc.lunarwerx.com/terms/)

<div align="center">

[thatonedisc.lunarwerx.com](https://thatonedisc.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
