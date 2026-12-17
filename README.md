# Whop! MVP library

Shared MVP tracks for Whop!. The mod reads `index.json` from this repo over
`https://raw.githubusercontent.com/sod3um/whop-mvp/main/` and downloads missing tracks into
`C:/Whop/mvp/<id>/` (Misc -> MVP Music -> Sync Library, or "Sync on start").

## Add a track

1. Put the files in `tracks/<id>/`: the audio (`.mp3` or `.wav`, up to 40 MB) and a cover
   (`.png` or `.jpg`, square, 256-512 px is enough).
2. Add an entry to `index.json`:

```json
{
  "tracks": [
    {
      "id": "my_track",
      "title": "Track Title",
      "artist": "Artist",
      "audio": "tracks/my_track/track.mp3",
      "cover": "tracks/my_track/cover.png"
    }
  ]
}
```

Rules the mod checks:

- `id`: lowercase letters, digits, `_` and `-` only; it becomes the folder name.
- `audio` / `cover`: paths inside this repo, no `..`, no `:` and no leading `/`.
- Files over 40 MB are skipped.

## Copyright

This repo is public. Upload only music you made yourself or that is licensed for
redistribution (royalty-free / Creative Commons with attribution, etc.). Commercial songs
can get the repo taken down by a DMCA notice.