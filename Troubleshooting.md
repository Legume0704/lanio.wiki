## No streams appear

Check `/health` to confirm files are indexed. Look at logs for TMDB lookup errors or filename parse failures.

## Recordings don't appear

Files without a TMDB match are skipped unless `UNMATCHED_CATALOG=true` is set. When enabled, they appear in a separate **Unmatched Files on Local Network** catalog, not in Movies or Series.

- Confirm the file has a known video extension (`ts`, `mkv`, `mp4`, etc.). Subtitles, NFO files, and artwork are never listed.
- Check the scan logs: a file that is still playable is logged as `No TMDB match, listing as unmatched`.
- The directory is scanned at startup and when the file watcher sees changes. Use `POST /rescan` or `SCAN_CRON` if a new recording hasn't appeared.

## Recording poster or logo doesn't show

Poster sidecars are matched by filename, in the same folder as the video:

```
game-2026-11-9.ts
game-2026-11-9.jpg
```

- The image must have the same basename as the video. A folder-level `poster.jpg` is not used.
- Supported types are `jpg`, `jpeg`, `png`, and `webp` (upper-case extensions work too).
- If there is no matching image, the catalog falls back to showing the filename, which is expected.
- Adding or replacing the image does not require a rescan, but Stremio may cache the old tile until it refreshes the catalog.

## Wrong match

TMDB lookup is best-effort. You can force the correct match by adding the IMDb ID anywhere in the filename (or folder name for TV shows):

```
Batman Begins tt0372784.mkv
The Dark Knight (2008) tt0468569.mkv
```

Find the IMDb ID for any title by opening its IMDb page, it's in the URL:
`https://www.imdb.com/title/`**`tt0372784`**`/`

When an IMDb ID is present in the filename, the TMDB title search is skipped entirely.

However, I would still like to make this as robust as possible, so if you have titles that didn't match correctly, please submit an issue!

## Can't reach streams

Set `BASE_URL` to the IP/hostname Stremio can actually reach. This is commonly needed when running on a NAS or server that's not `localhost` from Stremio's perspective.

## Didn't detect changes

The file watcher can be unreliable with network-based storage. This can be mitigated by a few methods:

1. Restart Lanio and it will do a full scan of the media directory.
2. Hit `POST /rescan` (or `POST /<token>/rescan` if you have `PASSWORD` set) and it will trigger another rescan
    - Note this can be set up as a [webhook if you use radarr or sonarr](https://github.com/Legume0704/lanio/wiki/Installation-Guide#sonarr--radarr-webhooks-optional)
3. Set environment config `SCAN_CRON` to regularly rescan your media
    - Example: `0 3 * * *` will rescan every day at 3:00 AM.

If you believe that the file watcher should've detected changes, please submit an issue as I'm still working out the kinks 😅
