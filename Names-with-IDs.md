If jellybot cannot identify a file, but you know what it is, give the file a name with an ID. The name is `<provider>:<ID>` and the extension. jellybot uses this name before all other methods. The provider gives the titles.

| Name | Identity |
|---|---|
| `tmdb:603.mkv` | The movie with the TMDB ID 603. |
| `tmdb:1396:s01e02.mkv` | Season 1, episode 2 of the series with the TMDB ID 1396. |
| `imdb:tt0133093.mkv` | The movie or the episode with this IMDb ID. |
| `imdb:tt0903747:s01e02.mkv` | Season 1, episode 2 of the series with this IMDb ID. |
| `tmdb:603:part1.avi` | Part 1 of the movie with the TMDB ID 603, if the movie is in more than one file (see [below](#movies-in-more-than-one-file)). You can also use `imdb:tt0133093:part1.avi`. |
| `musicbrainz:<recording MBID>.flac` | The MusicBrainz recording. |
| `musicbrainz:<release MBID>/` | An album. Give this name to the folder of the album (see [below](#albums)). |
| `tmdb:603.iso` | A disc image of the movie with the TMDB ID 603 (see [DVDs and disc images](DVDs-and-disc-images#disc-images)). |
| `tmdb:603/VIDEO_TS/` | A DVD of the movie with the TMDB ID 603. Give this name to the parent folder of `VIDEO_TS` (see [DVDs and disc images](DVDs-and-disc-images#dvds)). |

You can find the IDs in the addresses of the provider pages, for example `themoviedb.org/movie/603`, `imdb.com/title/tt0133093`, and `musicbrainz.org/recording/<MBID>`.

If the name is not correct, or if the provider does not have the ID, the file stays unmatched. Its row shows the cause.

Sidecars go with the file: `tmdb:603.en.srt` goes with `tmdb:603.mkv`.

## Movies in more than one file

`tmdb:603:part1.avi` and `tmdb:603:part2.avi` become `The Matrix (1999) [tmdbid-603]-part1.avi` and `The Matrix (1999) [tmdbid-603]-part2.avi` in the folder of the movie. Jellyfin plays them as one movie.

- Give a part name to each file of the movie. Jellyfin does not join a part to a file without a part name.
- Only movies have parts. Episodes do not have parts.
- Jellyfin does not play DVD folders as parts.

## Albums

Give a folder the name `musicbrainz:<release MBID>`. The audio files in this folder and in its subfolders (for example `CD1` and `CD2`) then get the tracks of the release:

- The files get the tracks in the natural order of their names (`2` comes before `10`). The number of audio files must be the same as the number of tracks of the release.
- The length of each file must be within 10 seconds of the length of its track. If it is not, the file stays unmatched. Its row shows the cause.
- If a file in the folder has the name `musicbrainz:<recording MBID>`, it gets the track of that recording. The other files get the other tracks in order. Use this if the order of the names is not the order of the tracks.

## Identity after a rename

jellybot records the identity for the contents of the file (see [The database](The-database)). Because of this, the file keeps its identity if you rename it.

There is one exception: an audio file with complete tags. If the name of this file does not have an ID, jellybot uses its tags first.
