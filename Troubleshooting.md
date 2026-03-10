## No streams appear

Check `/health` to confirm files are indexed. Look at logs for TMDB lookup errors or filename parse failures.

## Wrong match

TMDB lookup is best-effort. You can force the correct match by adding the IMDb ID anywhere in the filename (or folder name for TV shows):

```
Batman Begins tt0372784.mkv
The Dark Knight (2008) tt0468569.mkv
```

Find the IMDb ID for any title by opening its IMDb page, it's in the URL:
`https://www.imdb.com/title/`**`tt0372784`**`/`

When an IMDb ID is present in the filename, the TMDB title search is skipped entirely.

## Can't reach streams

Set `BASE_URL` to the IP/hostname Stremio can actually reach. This is commonly needed when running on a NAS or server that's not `localhost` from Stremio's perspective.

## Didn't detect changes 

Restart Lanio and it will do a full scan of the media directory. I'm still working out the kinks so please report an issue and describe how exactly changes were made and I'll make adjustments to the file watcher.