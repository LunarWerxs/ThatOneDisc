# Changelog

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
- Makes MKV files from unprotected DVDs, and from Blu-ray images and folders, without losing quality.
- Joins the CDs of an audiobook into one file with chapters. This needs ffmpeg.
- Keeps a list of your sets and shows which discs are missing.
- Hands a protected DVD over to MakeMKV if that is installed. It does not break copy protection itself.
- Works with AI assistants and scripts through a built-in MCP server, a local web API and the `t1d` command.
- Comes with a setup that needs no administrator password, or as one single file. Updates itself once a day.
