# Adding a Video

## Use the [`bake`](https://github.com/breadtubetv/bake) library to download the data

```
bake import video --provider youtube --creator contrapoints --url https://www.youtube.com/watch?v=n9mspMJTNEY
```

This will make the following file

- `data/video/CHANNEL/SLUG.yml`

This will evolve as we give videos their own page, see: 
https://github.com/breadtubetv/breadtubetv/pull/198

## Add to Playlists

Edit `content/playlists/NAME.md`

```
videos:
- n9mspMJTNEY
```