No provider knows the contents of a DVD or of a disc image. Because of this, jellybot cannot identify them. Give each DVD or disc image a name with the ID of its movie. For example, use `tmdb:603` or `imdb:tt0133093` (see [Names with IDs](Names-with-IDs)).

If a DVD or a disc image does not have this name, it stays unmatched. jellybot does not send queries to OpenSubtitles or srrDB for it.

## DVDs

A `VIDEO_TS` folder with `.vob` files in it is a DVD. Jellyfin plays a DVD as one video. Give the name to the parent folder of `VIDEO_TS`:

```
tmdb:603/VIDEO_TS/VTS_01_1.VOB
```

jellybot copies or moves the `VIDEO_TS` folder as one unit into the folder of the movie:

```
Movies/The Matrix (1999) [tmdbid-603]/VIDEO_TS/
```

- A DVD can only be a movie. No other video can go into the folder of the movie.
- Without `-r`, jellybot finds only the DVDs with their parent folders directly in `SOURCE`. `SOURCE` cannot be the parent folder of a DVD.
- jellybot does not read Blu-ray folders (`BDMV`).
- If a step fails, all the files of the DVD stay in the source folder (see [Safety](Safety)).

## Disc images

Jellyfin plays an `.iso` file of a DVD or of a Blu-ray as one video. Because of this, jellybot copies or moves the file as it copies or moves other videos:

```
tmdb:603.iso  →  Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603].iso
```

jellybot does not read `.img` files.
