Applying Void Resistance is useless without Void Crafting being installed and active, so the current API is not separate from the main project.

`VoidCraftingAPI#setVoidResistance` takes an `ItemStack` and a `Position`. Void Recipes use the same Position logic to calculate where to drop results. Void-Resistance is essentially the `replicate` mechanic applied to a specific stack.

## Applying Void Resistance

To create a Position, `PositionBuilder` is also provided in the API. Its default values are:
- `0.0f` for `x` and `z`
- `5.0f` for `radius`
- `minecraft:the_end` for `world`
- `false` for `absolute`

Each of these fields' uses are documented in the [Recipe Format](Recipe-Format) page.

### Example

Below is an example of applying Void Resistance to a stack:
```java
Position pos = new PositionBuilder()
    .radius(10.0f)
    .absolute(true)
    .build();
VoidCraftingAPI.setVoidResistance(stack, pos);
```

This will append a new NBT compound to the stack:

```
VoidResistance: {
  X: 0.0, 
  Z: 0.0, 
  Radius: 10.0, 
  World: "minecraft:the_end", 
  Absolute: 1b
}
```

When dropped in the void, this stack will appear in a 10-block radius in the End dimension around where it fell.

### Using NBT

`Position` objects are read from a stack with `VoidCraftingAPI.getVoidResistancePosition`, which uses the `Position.fromNbt` method. This means that you can encode Void Resistance directly via NBT, but the API method is preferred.

## Client Behavior

When Void Crafting is installed on the client, tooltips will appear on items with Void Resistance. This behavior is defined in `VoidCraftingAPI.appendVoidResistanceTooltip`. When advanced tooltips are enabled, a dark gray subtext showing all the Position information will appear under the "Void-Resistant" label.
