Each flag also reads an environment variable. The name of the variable is `JELLYBOT_` and the name of the flag in upper case, with `_` in place of `-`. For example, `--tmdb-api-key` reads `JELLYBOT_TMDB_API_KEY`.

| Flag | Default | Description |
|---|---|---|
| `--move` | copy | Start in move mode. The `m` key changes the mode. |
| `-r`, `--recursive` | off | Scan the subfolders. The `r` key changes this setting. |
| `--chmod` | | Octal mode overrides: `D0750` for folders, `F0640` for files, `0755` for both. |
| `--chown` | | An owner override as numeric `UID:GID`, for example `1000:1000`. |
| `--jobs` | 4 | The number of files to identify at the same time. |
| `--db` | `~/.cache/jellybot/jellybot.db` | The path of the [database](The-database). |
| `--log-file` | | The log file of the TUI. |
| `--debug` | off | Write more data to the log. |
| `--tmdb-api-key` | | The TMDB API key or API read access token. This key is necessary for videos. |
| `--opensubtitles-api-key` | | The OpenSubtitles API key. |
| `--acoustid-api-key` | | The AcoustID application key. |
| `--acoustid-min-score` | 0.9 | The lowest AcoustID score to accept: more than 0 and not more than 1 (see [Identification](Identification#audio)). |
| `--imdb-cross-check` | off | Remove an ambiguous OpenSubtitles candidate if its TMDB record has a different IMDb ID (see [Identification](Identification#ambiguous-videos)). |
| `--movies-dir`, `--shows-dir`, `--music-dir`, `--unidentified-dir` | `Movies`, … | The names of the library folders. |
| `--unidentified-flat` | off | Put unidentified files directly in `Unidentified/`, without their subfolders. If two files have the same name, their rows show a conflict. |

For the API keys, see [Installation](Installation#api-keys).

## Modes and owners

jellybot applies `--chmod` and `--chown` to the files that it copies or moves, to their sidecars, and to the folders that it makes. jellybot does not change folders that exist.
