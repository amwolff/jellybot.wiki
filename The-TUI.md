To start the TUI, run this command:

```
jellybot tui SOURCE DESTINATION
```

The left pane shows the files in `SOURCE`. On the same row, the right pane shows the destination of each file. If a file stays in the source folder, the right pane shows the cause. A warning (⚠) below a row shows a problem with the file or with its sidecars.

## The status lines

The first status line shows the settings of the apply step and of the scan:

```
mode: COPY · recursive: on · chmod D0750,F0640 · chown 1000:1000
```

The second status line shows the counts of the plan. It does not show a count of zero:

```
40/42 matched, 1 ambiguous, 1 unmatched, 1 warning · ready: 39 (182.4 GiB) · 12 other files
```

- **ready:** the number of files that the apply step copies or moves, and their size.
- **other files:** the number of files that jellybot does not show in the list (see [Usage](Usage#files-that-stay-in-the-source-folder)).

## Keys

| Key | Action |
|---|---|
| `↑`/`↓`, `k`/`j`, `pgup`/`pgdn`, `g`/`G` | Move the cursor. |
| `space` | Skip the row, or include it again. |
| `m` | Change between copy mode and move mode. |
| `r` | Set the recursive scan on or off. jellybot scans again. |
| `u` | Send an unmatched file to `Unidentified/`. |
| `c` | Show the next candidate of an ambiguous file. |
| `R` | Identify the file again, without the cache. |
| `a` | Apply the plan. jellybot asks first. |
| `q`, `ctrl+c` | Quit. |

## Ambiguous files

OpenSubtitles can link one file to more than one movie or episode (see [Identification](Identification#ambiguous-videos)). The row then shows each candidate and the number of subtitles that link it. The candidate with the most links is first. The `c` key shows the next candidate. jellybot records your selection in the [database](The-database).

## Identify a file again

jellybot keeps the provider responses in the [database](The-database). But a provider can know a file now that it did not know before. To identify the file again without the cache, press `R` on its row.

## Apply the plan

When you press `a`, jellybot asks first:

```
Copy 39 files (182.4 GiB) to /srv/media? 1 file with ⚠ stays in the source. y/n
```

To start the apply step, press `y`. To stop it after the current file, press `ctrl+c`.
