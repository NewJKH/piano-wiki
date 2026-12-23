# First piano

## Placeable piano

Placing and playing a placeable piano requires `piano.place` and `piano.use`.

1. Type `/piano model`.
2. Hold the "Piano (placeable)" item you receive.
3. Right-click a block.
4. Right-click the placed piano.
5. Press `t` with English input.
6. Close the screen with ESC.
7. Left-click the piano once.

Step 4 seats the character at the keys and the view circles the piano. The `t` in step 5 is middle C (C4). Step 7 removes the piano and returns the placeable item to the inventory.

### Placement rules

The piano is placed in the block next to the clicked face, with the keys facing the player who placed it. It is 2 blocks wide and both blocks must be empty. Outside creative mode 1 placeable item is used. The position is saved in `plugins/Piano/pianos.yml`. If the model looks reversed, set `piano.model-yaw-offset` in `config.yml` to `180`.

### Placing by coordinates

```text
/piano place <world> <x> <y> <z> [south|west|north|east]
```

Places a piano at the coordinates, for use from the console and command blocks. The direction is the side the keys face and defaults to `south`.

### Taking back and removing

Left-clicking a placed piano once removes it and returns the placeable item. With a full inventory the item drops at the player's feet. `/piano remove` removes only the piano in view and returns no item. Both require `piano.place`, and removing a piano in use closes the player's screen.

## Marking an anvil as a piano

With `piano.anvil` an anvil can be marked as a piano, and right-clicking a marked anvil opens the piano screen. Marked positions are saved in `piano.anvils` in `config.yml`.

| Command | Description |
|---|---|
| `/piano set` | Marks the anvil in view (within 6 blocks) as a piano |
| `/piano set <x> <y> <z>` | Marks the anvil at the coordinates |
| `/piano unset` | Unmarks the anvil in view |
| `/piano unset <x> <y> <z>` | Unmarks the anvil at the coordinates |

## Piano item

The piano item looks like a note block, and right-clicking with it in hand opens the piano screen. `/piano item [player]` gives the item. It requires `piano.item` for yourself and `piano.others` for another player. With `general.give-item-on-join` on (default true), players with `piano.use` receive one on join.

## Limits

| Key | Values | Default | Description |
|---|---|---|---|
| `piano.max-placed` | 0 or more | 0 | Placed pianos on the whole server, 0 means no limit |
| `stage.default-max-pianos` | 0 or more | 0 | Placed pianos in one stage, 0 means no limit |

The key layout is in [Playing](../playing.en.md).
