jellybot organizes media files into a [Jellyfin](https://jellyfin.org) library. It identifies each file by its contents, not by its name. For example, jellybot can identify a file with the name `movie.mkv` and copy it to this path:

```
Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603].mkv
```

jellybot uses only deterministic methods: file hashes, exact file sizes, tags in the files, and audio fingerprints. jellybot records each lookup in a local database. Because of this, the first run is slow and the next runs are fast.

## Get started

- [Installation](Installation): how to install jellybot, the other programs that it uses, and the API keys.
- [Usage](Usage): the commands, the library folders, and the files that stay in the source folder.
- [Flags](Flags): the flags and their environment variables.
- [The TUI](The-TUI): the two panes, the status lines, and the keys.

## How jellybot works

- [Identification](Identification): how jellybot identifies a video or an audio file.
- [Library layout](Library-layout): the folders and the names that jellybot gives to each file.
- [Names with IDs](Names-with-IDs): how to give a file its ID if jellybot cannot identify it.
- [DVDs and disc images](DVDs-and-disc-images): `VIDEO_TS` folders and `.iso` files.
- [Subtitles and lyrics](Subtitles-and-lyrics): the files that go with a video or a track.
- [Album images](Album-images): the cover and the other images of an album.

## Reference

- [Safety](Safety): how jellybot keeps your files safe.
- [The database](The-database): what jellybot records, and for how long.
- [FAQ](FAQ): questions about Jellyfin and jellybot.
- [Data sources](Data-sources): the providers that jellybot uses.
