# Creating a Channel

## Use the [`bake`](https://github.com/breadtubetv/bake) library to create the initial data

```
bake channel import petercoffin youtube https://www.youtube.com/petercoffin
```

This will make the following files

- `data/channels/SLUG.yml`
- `content/channel/SLUG.md`
- `static/img/channels/SLUG.jpg`

`SLUG` is the unique identifier of a channel, don't put spaces, dashes, or underscores in it.

## Add Tags

`data/channel/SLUG.md`

The current tags in the system are listed on https://breadtube.tv/channels/.

For now add a breadtube tag (though at this point there's no real reason why, watch this space.

```
tags:
- breadtube
- organizing
- education
- activism
- anarchism
- communism
- capitalist realism
```

## Add Social

`data/channels/SLUG.yml`

Add the social service under the key, eg:

```
providers:
  facebook:
    name: Contrapoints
    slug: ContraPoints
    url: https://www.facebook.com/contrapoints/
```

```
providers:
  patreon:
    name: Peter Coffin
    slug: petercoffin
    url: https://www.patreon.com/petercoffin
```

# Updating a Channel

This updates the YouTube subscriber count.

```
bake channel update petercoffin
```

# Updating all Channels

```
bake channel update
```