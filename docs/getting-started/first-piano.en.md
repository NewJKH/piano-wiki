# First piano

## Placeable piano

Permissions `piano.place` and `piano.use` are required.

1. Type `/piano model`.
2. Hold the "Piano (placeable)" item.
3. Right-click a block.
4. Right-click the placed piano.
5. Press `t` with English input.
6. Close the screen with ESC.
7. Left-click the piano once.

`t` is middle C (C4).

Step 4 seats the character at the keys and the view circles the piano.

Step 7 removes the piano and returns the placeable item to the inventory.

### Placement rules

| Item | Details |
|---|---|
| Position | The block next to the clicked face |
| Facing | Keys face the player who placed it |
| Size | 2 blocks wide, both blocks must be empty |
| Item use | 1 item outside creative mode |
| Storage | `plugins/Piano/pianos.yml` |

If the model looks reversed, set `piano.model-yaw-offset` in `config.yml` to `180`.

### Placing by coordinates

Use this from the console or a command block.

```text
/piano place <world> <x> <y> <z> [south|west|north|east]
```

The direction is the side the keys face and defaults to `south`.

### Taking back and removing

| Method | Result | Permission |
|---|---|---|
| Left-click the piano once | Piano removed, placeable item returned | `piano.place` |
| Look at the piano and run `/piano remove` | Piano removed, no item returned | `piano.place` |

If the inventory is full, the item drops at the player's feet.

Removing a piano closes the screen of the player using it.

## Marking an anvil as a piano

Permission `piano.anvil` is required.

| Command | Description |
|---|---|
| `/piano set` | Marks the anvil in view (within 6 blocks) as a piano |
| `/piano set <x> <y> <z>` | Marks the anvil at the coordinates |
| `/piano unset` | Unmarks the anvil in view |
| `/piano unset <x> <y> <z>` | Unmarks the anvil at the coordinates |

Right-clicking a marked anvil opens the piano screen.

Marked positions are saved in `piano.anvils` in `config.yml`.

## Piano item

The piano item looks like a note block and opens the piano screen on a right-click with it in hand.

| Item | Details |
|---|---|
| `/piano item [player]` | Gives the piano item |
| Permission | `piano.item`, `piano.others` for another player |
| `general.give-item-on-join` | Gives one on join to players with `piano.use` (default true) |

## Limits

| Key | Values | Default | Description |
|---|---|---|---|
| `piano.max-placed` | 0 or more | 0 | Placed pianos on the whole server, 0 means no limit |
| `stage.default-max-pianos` | 0 or more | 0 | Placed pianos in one stage, 0 means no limit |

The key layout is in [Playing](../playing.en.md).
