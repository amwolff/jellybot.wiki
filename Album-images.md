Album images go with the tracks of their album. They keep their names:

```
Music/Artist/Album (Year)/folder.jpg
```

## The names that Jellyfin reads

Jellyfin reads images with these names in the album folder. The extension can be `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.tbn`, or `.svg`.

- **Cover:** `folder`, `cover`, `poster`, `jacket`, `default`, or `albumart`.
- **Other album art:** `logo`, `clearlogo`, `clearart`, `cdart`, `disc`, `banner`, `landscape`, and `thumb`.
- **Backdrops:** `fanart`, `background`, `art`, and `backdrop`. These names can also have a number from 1 to 20, for example `fanart-1` or `backdrop2`.

Upper case and lower case are the same: Jellyfin reads `Folder.JPG` and `folder.jpg` in the same way.

Jellyfin does not read other names, for example `front.jpg` or `back.jpg`. Because of this, jellybot keeps these images in the source folder. jellybot also keeps empty images and the `extrafanart` folder (more backdrops) in the source folder.

If there is no cover, Jellyfin uses a cover in the tags of a track, or a cover from TheAudioDB.

## Multi-disc albums

If the disc folders of an album (`CD1`, `Disc 2`, …) do not have a cover, jellybot uses the images in their parent folder.

## When the images stay in the source folder

The images go only if all the tracks of the album folder go to one album. If the tracks go to more than one album, the images stay in the source folder with a warning. The images also stay if the library has a different file with the same name.

To add images yourself, put them into the album folder: `Music/Artist/Album (Year)/`. For example, do this for an album that an earlier version of jellybot moved. Then scan the library again in Jellyfin.
