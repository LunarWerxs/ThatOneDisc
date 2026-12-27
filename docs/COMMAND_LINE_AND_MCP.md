# ThatOneDisc from the command line and AI tools

ThatOneDisc answers on `http://127.0.0.1:17424`, on your own computer only. The small window, scripts and AI assistants all use the same live data.

## Command line

The setup installs `t1d` next to the program. Tick **Let me type t1d in a terminal** and it works from any folder. It is also a separate file, `t1d.exe`, on the [releases page](https://github.com/LunarWerxs/ThatOneDisc/releases/latest).

| Command | What it does |
| --- | --- |
| `t1d status` | What the drives are doing right now, if ThatOneDisc is running |
| `t1d drive D` | Which drive this is and what is in it |
| `t1d rip D` | Copies the disc in drive D, damaged spots included |
| `t1d rip D --anyway` | The same, also when you have this disc already |
| `t1d mend D "C:\Copies\My CD"` | Goes on with a damaged copy, with that disc in the drive |
| `t1d wanted add "Learn Italian" --discs 8` | Puts a set on the list of what you still want to copy |
| `t1d wanted` | Shows that list |
| `t1d name "2026-12-27.iso" "Wedding 2006"` | Gives an ISO copy its real name |
| `t1d assemble "C:\Copies\My audiobook"` | Joins the discs of an audiobook into one file. Needs ffmpeg |
| `t1d mkv "C:\Copies\Wedding.iso" --titles all` | Makes MKV files from an unprotected DVD or Blu-ray image, folder or DVD drive |
| `t1d verify-cd "C:\Copies\My CD" --online` | Compares a CD copy with what others read from the same CD (AccurateRip). A copy can be fine and still not match, because drives start a few samples early or late. `--ctdb` asks the CUETools database |
| `t1d lookup "C:\Copies\My CD" --kind cd` | Finds artist, title and tracks |
| `t1d tag "C:\Copies\My CD" --artist "Name" --album "Title" --apply` | Writes tags into the FLAC files. Without `--apply` nothing is changed yet |
| `t1d iso list "C:\Copies\Photos.iso"` | What is in an image. Also `extract`, `create`, `convert`, `mount`, `unmount`, `verify`, `split` and `join` |
| `t1d iso convert old.cue --out new.iso` | Turns BIN/CUE, NRG, MDF or IMG into an ISO |
| `t1d burn data D "C:\Photos"` | Burns a folder. Also `iso`, `audio` and `erase`. `t1d burn drives` lists your burners |
| `t1d shrink run "C:\Copies\Wedding.iso" --target dvd5 --format mp4` | Makes a film fit on a DVD, a Blu-ray or in a number of MB. Needs ffmpeg |
| `t1d speed benchmark D` | How fast this drive reads, from start to end. `scan` looks for weak spots, `info` says what the disc is |
| `t1d dat-verify game.iso redump.dat` | Checks an image against a Redump, No-Intro or TOSEC list |
| `t1d archive <link> --out "C:\Books"` | Makes one audiobook from a recording on Archive.org. Needs ffmpeg |
| `t1d stats` | How fast your drives have been, and how often they slowed down |

`t1d --help` shows every command. Most of them take `--json`, for scripts.

`rip` and `mend` only run while ThatOneDisc itself is closed: two copiers never share a drive.

## Starting the program in another way

| Option | What it does |
| --- | --- |
| `ThatOneDisc.exe --mini` | Opens the small window |
| `ThatOneDisc.exe --tray` | Starts beside the clock, without a window |
| `ThatOneDisc.exe --no-watch` | Leaves the drives alone |
| `ThatOneDisc.exe --quit` | Closes the running one |
| `ThatOneDisc.exe --data-dir P` | Keeps its list and settings in folder P |

## AI assistants (MCP)

The MCP server has more than 30 tools. This connects it to Claude Code:

```powershell
claude mcp add --transport http thatonedisc http://127.0.0.1:17424/mcp
```

Or let your assistant start it by itself:

```powershell
claude mcp add thatonedisc -- "C:\path\to\ThatOneDisc.exe" --mcp
```

Once connected, you can ask things like "which discs still need a wipe, and where?", "which discs of this set are missing?" or "open the tray when this one is done".

Some tools change things: they open a tray, start a copy or write tags. The tools say so, so that your assistant can ask you first.

## Other programs it can use

| Program | What for | Without it |
| --- | --- | --- |
| [ffmpeg](https://ffmpeg.org/) | Joining the CDs of an audiobook into one `.m4a` with chapters, recordings from Archive.org, and making films smaller | You keep one FLAC file for each track, and films as big as they are |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Listening to a disc to find out which book it is | An unknown disc gets the date as its name |
| [MakeMKV](https://www.makemkv.com/) | Copy-protected DVDs, which ThatOneDisc does not copy | It says that the disc is protected, and stops |

ThatOneDisc looks for ffmpeg and Whisper in `%LOCALAPPDATA%\ThatOneDisc\tools` and in your `PATH`.

[Back to ThatOneDisc](../README.md)
