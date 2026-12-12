To install jellybot, run this command:

```
go install github.com/amwolff/jellybot/cmd/jellybot@latest
```

## Other programs

jellybot can use two other programs. jellybot finds them in `PATH`. If jellybot cannot find a program, it cannot do the steps that use the program.

| Program | Use | Installation |
|---|---|---|
| `fpcalc` (Chromaprint) | Identify audio files without tags (see [Identification](Identification#audio)). | `apt install libchromaprint-tools` or `brew install chromaprint` |
| `ffmpeg` and `ffprobe` | Convert subtitles in `.txt` files (see [Subtitles and lyrics](Subtitles-and-lyrics#subtitles-in-txt-files)). | `apt install ffmpeg` or `brew install ffmpeg` |

## API keys

The keys are free for non-commercial use. srrDB and MusicBrainz do not use keys.

| Provider | Use | Flag | Key page |
|---|---|---|---|
| TMDB | The names of all videos | `--tmdb-api-key` | <https://www.themoviedb.org/settings/api> |
| OpenSubtitles | The identification of videos by their hash | `--opensubtitles-api-key` | <https://www.opensubtitles.com/en/consumers> |
| AcoustID | The identification of audio files without tags | `--acoustid-api-key` | <https://acoustid.org/new-application> |

For TMDB, you can use the API key or the API read access token.

Each flag also reads an environment variable (see [Flags](Flags)). If you set these variables, it is not necessary to type the keys each time:

```
export JELLYBOT_TMDB_API_KEY=...
export JELLYBOT_OPENSUBTITLES_API_KEY=...
export JELLYBOT_ACOUSTID_API_KEY=...
```
