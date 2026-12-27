# boombox-3d: 80s twin-deck boombox (3D model)

A portable twin-deck radio cassette recorder, modelled and rendered with
[bob](https://github.com/Bndrwe/bob) 1.3.2 (MIT). The design is original and uses no real brand.

## Files

| File | What it is |
|---|---|
| `boombox_angle.png` | Angled picture |
| `boombox_front.png` | Front picture |
| `twin_deck_boombox.glb` | 3D model, opens in Blender and other glTF viewers |
| `twin_deck_boombox.pipe` | The bob script that builds the model |

## Rebuild

With `bob` installed:

```sh
bob eval --scene --out twin_deck_boombox.glb --render boombox_angle.png twin_deck_boombox.pipe
```

For the front picture, change the script's `camera(...)` line to
`camera((0.0, -1.42, 0.40), (0, 0, 0.235), fov=34)`, then run:

```sh
bob eval --size 1800x1150 --spp 96 --render boombox_front.png twin_deck_boombox.pipe
```
