## Does Jellyfin read the 1-01 names of a multi-disc album?

No. Jellyfin reads the disc numbers and the track numbers only from the tags of a file. It does not read them from the name of a file or from disc folders, for example `CD1`. Disc folders only tell Jellyfin that the folders are parts of one album. The `1-01` names put the files in the correct order in a file browser and in other players.

jellybot does not write tags. Because of this, Jellyfin can show a track without tags in an incorrect order (see [Library layout](Library-layout#music)).

## Must the names of album images be in lower case?

No. Jellyfin reads `Folder.jpg`, `FOLDER.JPG`, and `folder.jpg` in the same way (see [Album images](Album-images)).

## Where do I put covers that jellybot did not move?

Put them into the album folder: `Music/Artist/Album (Year)/` (see [Album images](Album-images#when-the-images-stay-in-the-source-folder)).

## Why did jellybot keep `front.jpg` in the source folder?

Jellyfin does not read this name. Rename the image to `cover.jpg` or `folder.jpg`, and then scan again (see [Album images](Album-images#the-names-that-jellyfin-reads)).

## Why does jellybot not identify a short track?

AcoustID does not know tracks shorter than approximately 13 seconds. Because of this, jellybot cannot identify these tracks by their fingerprint. Give the track or its album a name with an ID (see [Names with IDs](Names-with-IDs)).

## Why does jellybot not identify my DVD or `.iso` file?

No provider knows the contents of DVDs and disc images. Give them a name with an ID (see [DVDs and disc images](DVDs-and-disc-images)).
