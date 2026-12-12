## Commands

```
jellybot tui  SOURCE DESTINATION   # show the plan, then apply it with the "a" key
jellybot plan SOURCE DESTINATION   # print the plan and change nothing
```

`jellybot tui` shows the plan in two panes (see [The TUI](The-TUI)). It does not change files until you press `a` and then `y`. `jellybot plan` prints the plan and does not change files.

## The destination folder

`DESTINATION` is the root folder of your libraries. jellybot writes into these folders:

| Folder | Jellyfin library type |
|---|---|
| `Movies/` | Movies |
| `Shows/` | Shows |
| `Music/` | Music |
| `Unidentified/` | Home Videos and Photos (Jellyfin does not do lookups in this type of library) |

The `--movies-dir`, `--shows-dir`, `--music-dir`, and `--unidentified-dir` flags change the names of these folders. [Library layout](Library-layout) shows what jellybot puts into each folder.

## The scan

Without `-r`, jellybot scans only the files directly in `SOURCE`. With `-r`, jellybot also scans the subfolders. In the TUI, the `r` key changes this setting, and jellybot scans again.

jellybot reads these files. The extensions can be in upper case or in lower case.

| Type | Extensions |
|---|---|
| Video | `.mkv`, `.mk3d`, `.mp4`, `.m4v`, `.avi`, `.divx`, `.xvid`, `.mov`, `.wmv`, `.asf`, `.ts`, `.m2ts`, `.mts`, `.m2t`, `.webm`, `.mpg`, `.mpeg`, `.mpe`, `.ogm`, `.ogv`, `.flv`, `.f4v`, `.rm`, `.rmvb`, `.3gp`, `.3g2`, `.mxf`, `.dv`, `.wtv`, `.dvr-ms` |
| Disc image | `.iso` (see [DVDs and disc images](DVDs-and-disc-images)) |
| DVD | A `VIDEO_TS` folder (see [DVDs and disc images](DVDs-and-disc-images)) |
| Audio | `.mp3`, `.flac`, `.m4a`, `.aac`, `.ogg`, `.oga`, `.opus`, `.wav`, `.wma`, `.ape`, `.wv`, `.aiff`, `.aif`, `.dsf`, `.mka` |
| Subtitles | `.srt`, `.ass`, `.ssa`, `.vtt`, `.sub`, `.idx`, `.sup`, and subtitles in `.txt` files (see [Subtitles and lyrics](Subtitles-and-lyrics)) |
| Lyrics | `.lrc`, `.elrc` |
| Album images | Images with the names that Jellyfin reads (see [Album images](Album-images)) |

## Files that stay in the source folder

These files stay in `SOURCE`:

- **Unmatched files:** jellybot cannot identify these files. To send an unmatched file to `Unidentified/`, press `u` on its row. The file keeps its name and its path below `SOURCE`. With `--unidentified-flat`, the file keeps only its name.
- **Other files:** these files are not media files, sidecars, or album images, for example `.nfo` files. jellybot does not show them in the list. The status line and the summary of `jellybot plan` show the number of these files, for example `12 other files`.
- **Rows that you skip:** to skip a row, press `space`. To include the row again, press `space` again.
- **Files with a problem:** for example, a conflict at the destination, a name that is too long, or a subtitle file that jellybot cannot convert. The row shows the cause.

## Copy or move

jellybot copies files by default. `--move` starts jellybot in move mode. The `m` key changes the mode.

A move is a rename. If the destination is on a different filesystem, jellybot copies the file and makes sure that the copy is correct. Then jellybot removes the source file (see [Safety](Safety)).
