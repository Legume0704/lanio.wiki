Filenames need to be parseable. Standard naming conventions work well:

**Movies**

```
The Dark Knight (2008).mkv
Oppenheimer.2023.1080p.BluRay.mkv
```

**TV shows** - put episodes in a folder named after the show:

```
Breaking Bad/
  Breaking.Bad.S01E01.Pilot.mkv
  Breaking.Bad.S01E02.mkv
Severance (2022)/
  Severance.S01E01.mkv
```

The folder name is used as the show title for TMDB lookup, so name folders clearly.

## Unmatched files

Files that cannot be matched to TMDB are skipped by default. Set `UNMATCHED_CATALOG=true` to add a separate **Unmatched Files on Local Network** catalog for recordings and other video files that have no TMDB entry. See the [Deployment Guide](Deployment-Guide#environment-variables) for the environment variable.

- Only known video files are listed (`mkv`, `ts`, `mp4`, `avi`, `mov`, and similar), so subtitles, NFO files, and artwork are never included.
- Files are ordered newest first by creation date, using the filename as the title.
- Selecting a file plays it directly with no transcoding.
- This catalog is separate from the Movies and Series catalogs, which are unchanged.
- A file that later matches TMDB is removed from this catalog automatically.

### Poster and thumbnail sidecars

To show a channel logo or poster for a recording, place an image beside the video with the same basename:

```
recordings/
  game-2026-11-9.ts
  game-2026-11-9.jpg
```

This also works in per-event folders:

```
2026-11-09 TNT Sports 1/
  recording.ts
  recording.jpg
```

- Supported image types are `jpg`, `jpeg`, `png`, and `webp`, including upper-case file extensions.
- If several images match, Lanio uses the first in this order: `jpg`, `jpeg`, `png`, `webp`.
- Folder-level images such as `poster.jpg` are not used; the image must share the video's filename.
- Without a matching image, the catalog shows only the filename.

Images are looked up when the catalog is requested, so adding or replacing a sidecar takes effect without a rescan. Stremio may still cache the tile until it refreshes the catalog.
