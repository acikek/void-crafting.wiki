The recipe `type` string is `voidcrafting:void_crafting`.

## Fields

### `input`

An `Ingredient` object, like those found in [vanilla recipe types](https://minecraft.fandom.com/wiki/Recipe).
```json
"input": {
  "item": "minecraft:stick"
}
```

### `x` and `z`

Coordinate offsets from a world's `0, 0`. Both default to `0.0`.
```json
"x": 5.0,
"z": 10.0
```

### `radius`

The radius of the circle that items can spawn at around `0, 0`. Defaults to `5.0`.

```json
"radius": 15.0
```

### `world`

The `Identifier` string of the world that the result will spawn in. Defaults to `minecraft:the_end`.<br>
**WARNING**: These strings are validated at runtime! Any invalid strings along with the recipe they appear in will be logged.

```json
"world": "minecraft:overworld"
```

### `absolute`

Whether the result items should spawn around the position that the item fell into the void at. Defaults to `false`, which spawns the items around `0, 0`. All other coordinate offsets still apply.

```json
"absolute": true
```

### `replicate`

Whether the result should be a copy of the input item. If `true`, the `result` field becomes optional. Defaults to `false`.

```json
"replicate": true
```

### `result`

An `ItemStack` object, like those found in [vanilla recipe types](https://minecraft.fandom.com/wiki/Recipe).
```json
"result": {
  "item": "minecraft:oak_planks",
  "count": 2
}