<a href="https://thatonedisc.lunarwerx.com"><img src="assets/readme.webp" alt="ThatOneDisc: save that one disc" width="100%"></a>

# ThatOneDisc

Copies scratched CDs and DVDs on Windows. When a disc gets stuck, it shows you exactly where to wipe.

**[Download for Windows](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc-Setup.exe)** · [Wipe a disc in your browser](https://thatonedisc.lunarwerx.com/#try)

Free, at home and at work, for Windows 10 and 11. There is also [one single file](https://github.com/LunarWerxs/ThatOneDisc/releases/latest/download/ThatOneDisc.exe) that runs without installing. To hear about new versions, choose **Watch › Custom › Releases** at the top of this page.

[What it does](#what-it-does) · [Protected discs](#copy-protected-discs) · [Command line and AI tools](docs/COMMAND_LINE_AND_MCP.md) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/PsWpeNUzhk)

<img src="assets/screenshots/live.webp" alt="The ThatOneDisc window: a CD in the drive with 179 of 240 damaged spots recovered, and two other discs with the place to wipe drawn on them" width="100%">

## What it does

- **Tells you where to wipe.** How far in from the outer edge, in inches, whether it is one mark or a whole ring, and how long the mark is.
- **Goes on where it stopped.** Take a disc out at any time. Clean it, put it back, and only what was missing is read again.
- **Keeps trying.** It reads damaged spots over and over, and puts a good copy together from several imperfect reads.
- **Checks its own work.** The joins are compared with the disc, and wrong sound it finds there is put right.
- **Copies CDs, DVDs and data discs.** Audio CDs become FLAC files, DVDs and data discs an exact ISO image.
- **Makes MKV files** from unprotected DVDs, and from Blu-ray images and folders, without losing quality.
- **Joins an audiobook into one file** with chapters, once all its CDs are in. This needs ffmpeg.
- **Keeps the list.** Every set with its discs as squares: copied, wants a wipe, or missing.
- **Works with AI assistants and scripts** through a built-in MCP server, a local web API and the `t1d` command.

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

Not for copying. Two extras do need one: **ffmpeg** joins the CDs of an audiobook into one file, and **Whisper** listens to a disc to find out which book it is. ThatOneDisc does not fetch them for you. [Where to put them](docs/COMMAND_LINE_AND_MCP.md#other-programs-it-can-use)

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

It makes MKV files from unprotected Blu-ray images and folders. It has not been tested with a Blu-ray in a real drive yet, so do not count on that.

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

No statistics about you. It asks GitHub once a day for a new version, and a book catalog for titles. When a scratched CD cannot be read well in any other way, it asks a public database of CD checksums and sends only where the tracks start. If you make the free account, it signs you in.

</details>

## Ideas and trouble

Tell us what you want from it, or which disc will not come right, on the [Issues tab](https://github.com/LunarWerxs/ThatOneDisc/issues) or on [Discord](https://discord.gg/PsWpeNUzhk).

This repository holds the documentation and the releases. The source code is not here. © 2026 LunarWerx LLC. All rights reserved. [License](LICENSE.md) · [Terms of use](https://thatonedisc.lunarwerx.com/terms/)

<div align="center">

[thatonedisc.lunarwerx.com](https://thatonedisc.lunarwerx.com) &middot; Made by [LunarWerx Studios](https://lunarwerx.com) &middot; [ThatOneFile](https://github.com/LunarWerxs/ThatOneFile) &middot; [ThatOneProcess](https://github.com/LunarWerxs/ThatOneProcess) &middot; [SageThumbs 2K](https://sagethumbs.lunarwerx.com)

</div>
