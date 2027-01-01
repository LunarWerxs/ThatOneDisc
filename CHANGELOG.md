# Changelog

## 0.3.1, 1 January 2027

- Buying a plan and typing in a license key work again. Please update: older versions can no longer buy.
- Fixed: two recorder discs of the same size (BD-RE, DVD-RAM, some DVD-RW) could be taken for the same disc and share one library entry.
- Fixed: many small scratches could end a copy that was almost complete.
- Fixed: large stream files of home-made Blu-rays were called damaged.
- A disc swapped in the middle of a copy is noticed, and a damaged library file can no longer hang the program.
- A CD with a data track now says that only its sound is saved.
- CD titles in Japanese are read, and more music CDs are recognised by name.

## 0.3.0, 30 December 2026

- New: **When a disc is copied**, on the Live page. The program can go on by itself: make an MKV of a film, make small copies of a music CD for your phone, keep a checked second copy on another drive, and keep a list of every disc with checksums for a spreadsheet.
- These four are the first paid parts, after a free trial. **Plus** ($2 a month or $20 a year) has the first three, **Work** ($5 a month or $50 a year for each PC) has all of them. Everything you had before stays free at home.
- The license is now like the one of our other programs: free for yourself, and a Work plan for any use at work, which you can try for 30 days.
- **About section in Settings.** Added LunarWerx branding and company links (GitHub, Privacy, and Terms) in Settings.
- **Faster, more accurate ripping & verification:** streaming FLAC encoding with AccurateRip and CTDB verification, AccurateRip offset calibration, ECMA-130 EDC-32 checks, drive cache probing, extended CUE/rip-log/M3U support, and pure-Rust FDK-AAC phone copies with ThatOneTag handoff.

## 0.2.6, 27 December 2026

- Fixed: with a big audiobook library, a CD that it could not name never started copying. A copy now starts within seconds, and the name comes while it runs.
- A disc that never says what it is gets its name from its track lengths and from the discs before and after it in the set.
- Fixed: after a screen went off and on, the small window could be three times its size and stay that way. It now goes back by itself.
- The folder of a disc without a name carries the time on your own clock.

## 0.2.5, 27 December 2026

This version repairs things that did not work in 0.2.4, although we said they did. If you made an MKV with an older version, make it again.

- Fixed: MKV files made from DVDs and Blu-ray folders were broken. Pictures, sound, subtitles, chapters and times are now checked against the disc, bit for bit, for DVD and for Blu-ray with H.264, MPEG-2, HEVC and VC-1.
- Sound tracks and subtitles keep the order they have on the disc. HDR10 is kept. A Dolby Vision film keeps its HDR10 picture, a 3D film becomes a flat one.
- Fixed: a good CD could be called "0.01 seconds missing" and come out for cleaning every time, because a sound on it looked like damage.
- Fixed: "check after burning" always said yes. It now reads the disc again and compares it.
- Fixed: burning an audio CD was always refused. Songs with another sample rate are converted, so they no longer play too fast or too slow.
- Fixed: shrinking a film to MP4 gave an MKV, and shrinking could fail on a DVD.
- Disc images can hold files of more than 4 GB, and making one no longer needs as much memory as the image is big.
- Two long file names that start alike no longer get in each other's way in a disc image.
- Clear sentences instead of raw error text when a drive cannot burn.

## 0.2.4, 27 December 2026

- Fixed: with a drive that cannot report errors, a copy was called clean although nobody could know. It now says that this drive cannot tell whether anything is damaged.

## 0.2.3, 27 December 2026

- Fixed: a scratched CD could be called clean while small stretches of wrong sound were left. It now finds these in more patterns, loud or quiet, and counts a spot as damaged as long as it cannot be sure.
- "Try again" on a copy that was finished looks more closely than the first time.
- Fixed: a new version could not install itself.

## 0.2.2, 27 December 2026

The first public version.

- Copies audio CDs to FLAC, and DVDs and data discs to an ISO image. It starts by itself when you put a disc in.
- Reads damaged spots over and over, puts a good copy together from several imperfect reads, and checks the joins against the disc.
- Says exactly where to wipe a disc that gets stuck: how far in from the outer edge, one mark or a whole ring, and how long the mark is.
- Goes on where it stopped when you put a disc back, also after a restart.
- Makes MKV files from DVDs, and from Blu-ray images and folders, without losing quality.
- Joins the CDs of an audiobook into one file with chapters. This needs ffmpeg.
- Keeps a list of your sets and shows which discs are missing.
- Hands a protected DVD over to MakeMKV if that is installed.
- Works with AI assistants and scripts through a built-in MCP server, a local web API and the `t1d` command.
- Comes with a setup that needs no administrator password, or as one single file. Updates itself once a day.
