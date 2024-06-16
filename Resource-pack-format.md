## Season colors

Season colors are specified per-block, per-biome.  
`/assets/simple_seasons/season_colors/{type}/{namespace}/{identifier}.json`
- `{type}` is the type of object the season color should be applied to
  - `block`
  - `item`
- `{namespace}` is the namespace of the object the season color should be applied to
  - E.x. `minecraft`
- `{identifier}` is the identifier of the object the season color should be applied to
  - E.x. `grass_block`

Season colors will automatically be registered with color providers using Fabric API on resource reload.

## Model tinting

Objects that have an untintable texture in vanilla require a `tintindex` to be added to their model for season colors to apply.  
Specifically, they require `"tintindex": 0` to be added to all faces that should be colored.

There are also default models included in Simple Seasons' default built-in resource pack that make adding tints to objects easier.
- `simple_seasons:block/leaves_2_layers`
  - Used for leaves with flowers in their texture
  - Two textures that allow you to only tint the leaves while leaving the flowers untinted
    - Requires you to split up the leaves texture into `leaves.png` and `leaves_flowers.png`
    - `all`: the texture that will not be tinted (flowers)
    - `all_tinted`: the texture that will be tinted (leaves)
- `simple_seasons:block/crop_season_overlay`
  - Used for crops that should only be partially tinted (e.x. wheat)
  - Two textures that allow you to tint parts of the crop texture
    - Requires you to split up the crop texture into `crop.png` and `crop_season_overlay.png`
    - `crop`: the texture that will not be tinted
    - `season_overlay`: the texture that will be tinted
- `simple_seasons:block/tinted_carpet`
  - Used for Moss Carpets
  - `minecraft:block/carpet` model, with tinting for the entire carpet block

## Example

See the [default built-in resource pack](https://github.com/steves-underwater-paradise/simple-seasons/tree/1.20.x/src/main/resources/resourcepacks/default) for an example of the resource pack format.
