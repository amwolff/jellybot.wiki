jellybot gives each file the folders and the name that Jellyfin reads. For videos, the names come from TMDB. For audio, the names come from the tags or from MusicBrainz.

## Movies

```
Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603].mkv
```

Jellyfin uses the ID in the name to find the correct movie. If jellybot has only the IMDb ID of a movie, the name has `[imdbid-tt0133093]` in place of the TMDB ID.

If a movie is in more than one file, each file gets a part number:

```
Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603]-part1.avi
Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603]-part2.avi
```

jellybot does not find the parts. You must give each part a name with an ID (see [Names with IDs](Names-with-IDs#movies-in-more-than-one-file)).

A DVD goes into the folder of its movie as `VIDEO_TS/` (see [DVDs and disc images](DVDs-and-disc-images)).

## Shows

```
Shows/Breaking Bad (2008) [tmdbid-1396]/Season 01/Breaking Bad (2008) - S01E01 - Pilot.mkv
```

Specials go into `Season 00`.

## Music

```
Music/Artist/Album (Year)/01 - Title.flac
```

The artist is the artist of the album. If jellybot does not know the artist of the album, it uses the artist of the track.

If an album has more than one disc, the name of each track starts with the number of its disc. All the discs of an album go into one folder:

```
Music/Artist/Album (Year)/1-01 - Title.flac
Music/Artist/Album (Year)/2-01 - Title.flac
```

If a track does not have a track number, its name is only its title.

Jellyfin reads the track numbers and the disc numbers from the tags of a file, not from its name (see [FAQ](FAQ#does-jellyfin-read-the-1-01-names-of-a-multi-disc-album)). jellybot does not write tags. Because of this, Jellyfin can show a file without tags in an incorrect order. This can occur if jellybot identified the file by its fingerprint or by a `musicbrainz:` name.

## Unidentified files

An unmatched file that you send to `Unidentified/` (the `u` key) keeps its name and its path below `SOURCE`:

```
Unidentified/Holidays/2019/beach.mp4
```

With `--unidentified-flat`, the file keeps only its name: `Unidentified/beach.mp4`.

## Sidecars

Subtitles and lyrics get the name of their main file, with their own suffix:

```
Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603].en.forced.srt
```

Album images keep their names (see [Album images](Album-images)).

## Characters and lengths

Filesystems or Jellyfin do not permit some characters in names. jellybot replaces these characters in titles. It uses the same replacements as Radarr:

| Character | Replacement |
|---|---|
| `: ` (a colon and a space) | ` - ` |
| `:`, `*` | `-` |
| `/`, `\` | `+` |
| `?` | `!` |
| `<`, `>`, `\|`, `"` | None (jellybot removes the character) |

jellybot also removes control characters and extra spaces. It removes dots and spaces at the start and at the end of a name. jellybot changes the extension to lower case.

A folder name or a file name can have a maximum of 255 bytes. This is the limit of most filesystems. jellybot does not make names shorter. If a name is longer than the limit, the file stays in the source folder. Its row shows the cause.
