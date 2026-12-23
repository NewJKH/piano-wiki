# Permissions

## Permission list

| Permission | Allows | Default | Config key |
|---|---|---|---|
| `piano.use` | Open and play the piano. The `/piano` command, the piano item, placed pianos | everyone | `permissions.use` |
| `piano.sound` | Change the instrument. `/piano sound` | everyone | `permissions.sound` |
| `piano.effect` | Change the effect. `/piano effect` | everyone | `permissions.effect` |
| `piano.sustain` | Switch sustain. `/piano sustain` | everyone | `permissions.sustain` |
| `piano.auto` | Auto play. `/piano auto` | everyone | `permissions.auto` |
| `piano.item` | Get the piano item. `/piano item` | everyone | `permissions.item` |
| `piano.place` | Place and take back pianos. `/piano model`, `place`, `remove`, `iaexport` | op | `permissions.place` |
| `piano.anvil` | Mark or unmark an anvil as a piano. `/piano set`, `unset` | op | `permissions.anvil` |
| `piano.npc` | Manage NPCs. `/piano npc` | op | `permissions.npc` |
| `piano.stage` | Manage stages. `/piano stage` | op | `permissions.stage` |
| `piano.reload` | Read the settings again. `/piano reload` | op | `permissions.reload` |
| `piano.others` | Use commands on another player | op | `permissions.others` |
| `piano.admin` | Admin screen `/piano admin`, stage area wand, update notices, `/piano debug` | op | `permissions.admin` |
| `piano.bypass` | Open a piano another player or an NPC is using | none | `permissions.bypass` |

A player without `piano.use` cannot use any subcommand of `/piano` and does not receive the piano item given on join.

## The permissions section

The default holder of each permission is set in the `permissions` section of [config.yml](config/config-yml.en.md).

```yaml
permissions:
  use: everyone
  sound: everyone
  effect: everyone
  sustain: everyone
  auto: everyone
  item: everyone
  place: op
  anvil: op
  npc: op
  stage: op
  reload: op
  others: op
  admin: op
  bypass: none
```

There are three values. `everyone` is every player and `op` is OPs. `none` is only players granted the permission by a permission plugin, so OPs do not have it by default. Any other value is rolled back and logged to the console.

An edit to `config.yml` is applied with `/piano reload`, at once to players who are online. A change made with the permission buttons of the [admin screen](admin-gui.en.md) is applied without a reload.

## Permission plugins

A permission granted to or removed from a player or group in a permission plugin takes precedence over the `permissions` defaults.

## Commands on another player

A name in the player position that is not your own targets another player, and `piano.others` is checked instead of the command's own permission. Names are case-insensitive, and the same check applies from the console.

| Command | Yourself | Another player |
|---|---|---|
| `open`, `close` | none | `piano.others` |
| `sound` | `piano.sound` | `piano.others` |
| `effect` | `piano.effect` | `piano.others` |
| `sustain` | `piano.sustain` | `piano.others` |
| `auto` | `piano.auto` | `piano.others` |
| `item` | `piano.item` | `piano.others` |
| `model` | `piano.place` | `piano.others` and `piano.place` |

Without the permission, the message names the required permission.

```text
You do not have permission. (piano.others)
```

## Known limit

!!! warning
    The Space (sustain) and `[`, `]` (instrument) keys inside the piano screen do not check `piano.sustain` or `piano.sound`. Right-clicking a marked anvil does not check `piano.use`.
