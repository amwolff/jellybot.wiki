jellybot identifies each file by its contents, not by its name. jellybot uses only deterministic methods: file hashes, exact file sizes, tags in the files, and audio fingerprints.

There is one exception: a file with a name in the form `tmdb:603.mkv`. jellybot uses this name before all other methods (see [Names with IDs](Names-with-IDs)).

## Videos

1. jellybot calculates the [OpenSubtitles hash](https://trac.opensubtitles.org/projects/opensubtitles/wiki/HashSourceCodes) of the file from its size and from its first and last 64 KiB. OpenSubtitles knows the hashes of many releases.
2. If OpenSubtitles does not find the hash, srrDB finds scene releases with the exact size of the file. jellybot calculates the CRC32 of the full file to make sure that a release is correct.
3. TMDB gives the names.

No provider knows the contents of a DVD or of a disc image. Because of this, you must give them a name with an ID (see [DVDs and disc images](DVDs-and-disc-images)).

## Ambiguous videos

Users link subtitles to movies by hand. Because of this, OpenSubtitles can link one hash to more than one movie or episode. jellybot then shows each candidate and the number of subtitles that link it. The candidate with the most links is first. In the TUI, the `c` key shows the next candidate (see [The TUI](The-TUI#ambiguous-files)).

With `--imdb-cross-check`, jellybot also compares IMDb IDs. If the TMDB record of a candidate has a different IMDb ID from OpenSubtitles, jellybot removes the candidate. A different IMDb ID is a sign of an incorrect link.

- If only one candidate stays, it is the identity of the file.
- If the check removes all the candidates, jellybot keeps all of them.
- For a series, the check uses one more TMDB request.

## Audio

1. If the file has tags (artist, album, and title), jellybot uses the tags for the path.
2. If the file does not have tags, `fpcalc` calculates a fingerprint. AcoustID finds the recording, and MusicBrainz gives the release.

AcoustID gives each match a score from 0 to 1. jellybot accepts a score of 0.9 or more. `--acoustid-min-score` changes this limit.

AcoustID does not know tracks shorter than approximately 13 seconds, for example a short intro. Because of this, jellybot cannot identify these tracks by their fingerprint. Give these tracks or their album a name with an ID (see [Names with IDs](Names-with-IDs#albums)).

## Sidecars and images

Subtitles, lyrics, and album images do not get an identity. They go with their video, track, or album (see [Subtitles and lyrics](Subtitles-and-lyrics) and [Album images](Album-images)).

## The cache

jellybot records each lookup in the [database](The-database). Because of this, the first run is slow and the next runs are fast.
