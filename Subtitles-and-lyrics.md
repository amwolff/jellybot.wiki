Subtitles (`.srt`, `.ass`, `.ssa`, `.vtt`, `.sub`, `.idx`, `.sup`) and lyrics (`.lrc`, `.elrc`) go with their main file. They keep their suffix:

```
Movie.en.forced.srt  →  Movies/The Matrix (1999) [tmdbid-603]/The Matrix (1999) [tmdbid-603].en.forced.srt
```

A sidecar goes with a main file in the same folder if its name starts with the name of the main file and a dot. For example, `Movie.en.srt` goes with `Movie.mkv`. Upper case and lower case are the same in this comparison.

Jellyfin finds the language and the flags (for example `forced`) in the suffix.

## Subtitle folders

Subtitles can also be in a `Subs`, `Sub`, `Subtitles`, or `Subtitle` folder next to the video. The folder name can be in upper case or in lower case.

- If the name of a file in this folder starts with the name of the video, the file goes with that video.
- If the folder is next to only one video, all its subtitle files go with that video. The full name of each file becomes the suffix: `Subs/English.srt` gives `.English.srt`.
- If the name starts with a number in the RARBG style, jellybot puts a dot after the number. Then Jellyfin can find the language: `Subs/2_English.srt` gives `.2.English.srt`.
- A folder with media files in it is not a subtitle folder.

## VobSub

VobSub subtitles (`.idx` and `.sub`) go only as a pair with the same name. A `.sub` file with text in it (MicroDVD) goes alone.

## Subtitles in .txt files

Jellyfin does not read subtitles in `.txt` files. Because of this, jellybot converts them to `.srt` files: `Movie.pl.txt` gives `.pl.srt`.

- If the file has SubRip subtitles, jellybot changes only the extension.
- ffmpeg converts MicroDVD, MPL2, TMPlayer, and SubViewer subtitles to SubRip.
- MicroDVD subtitles use frame numbers. For these subtitles, ffmpeg uses the frame rate of the video, unless the first line gives a frame rate.
- If a line does not have an end time, ffmpeg shows the line for 5 seconds. For example, the last line of a TMPlayer file does not have an end time.
- In move mode, jellybot removes the `.txt` file after the conversion. In copy mode, the `.txt` file stays.

In these conditions, jellybot does not convert a `.txt` file:

- jellybot cannot find ffmpeg (see [Installation](Installation#other-programs)).
- The file is not UTF-8. ffmpeg does not write the lines with other characters.
- The `.srt` file gets the same name as other subtitles of the video, for example `Movie.txt` next to `Movie.srt`.

The `.txt` file then stays in the source folder, and a warning (⚠) shows below its row. Convert these files yourself, and then scan again. The apply prompt shows the number of these files.
