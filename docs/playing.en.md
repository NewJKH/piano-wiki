# Playing

The piano screen is a modified anvil screen, and characters typed while it is open are read as keys. The keys are read as English letters and digits, so play with English input.

## Opening and closing

The piano screen opens with `/piano` or a right-click with the piano item, on a placed piano or on a marked anvil. It closes with ESC or `/piano close`. The inventory is stored away while the screen is open and returns on close.

## Control keys

| Key | Action |
|---|---|
| `1`–`0` `q`–`p` `a`–`l` `z`–`m` | 36 white keys (C2–C7 by default) |
| Shift + the same key | The black key just above that white key |
| `,` then a key | That one note 2 octaves lower |
| `.` then a key | That one note 1 octave higher |
| `-` / `=` | Octave down / up (−2 to +1), stays set |
| Space | Sustain on / off |
| `[` / `]` | Previous / next instrument |
| `\` | Next view (placed piano) |

## Keys and notes

This is the layout in the default state (C2–C7). Middle C (C4, MIDI 60) is `t`.

| Octave | C | C# | D | D# | E | F | F# | G | G# | A | A# | B |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2 | `1` | Shift+`1` | `2` | Shift+`2` | `3` | `4` | Shift+`4` | `5` | Shift+`5` | `6` | Shift+`6` | `7` |
| 3 | `8` | Shift+`8` | `9` | Shift+`9` | `0` | `q` | Shift+`q` | `w` | Shift+`w` | `e` | Shift+`e` | `r` |
| 4 | `t` | Shift+`t` | `y` | Shift+`y` | `u` | `i` | Shift+`i` | `o` | Shift+`o` | `p` | Shift+`p` | `a` |
| 5 | `s` | Shift+`s` | `d` | Shift+`d` | `f` | `g` | Shift+`g` | `h` | Shift+`h` | `j` | Shift+`j` | `k` |
| 6 | `l` | Shift+`l` | `z` | Shift+`z` | `x` | `c` | Shift+`c` | `v` | Shift+`v` | `b` | Shift+`b` | `n` |
| 7 | `m` | Shift+`m` | | | | | | | | | | |

## Shift and prefix keys

The prefix keys `,` and `.` apply to the next note only and expire 1 second after the press. The reachable range depends on the octave state and the prefix key, as in the table below. Notes outside the 88-key range (A0–C8, MIDI 21–108) make no sound. Shift on an E or B key is ignored.

| Octave state | Plain | `,` prefix | `.` prefix |
|---|---|---|---|
| `-` twice (−2) | A0 – C#5 | A0 – C#3 | C1 – C#6 |
| `-` once (−1) | C1 – C#6 | A0 – C#4 | C2 – C#7 |
| Default (0) | C2 – C#7 | A0 – C#5 | C3 – C8 |
| `=` once (+1) | C3 – C8 | C1 – C#6 | C4 – C8 |

In the default state the lowest note A0 is `,` then `6`, and the highest note C8 is `.` then `m`.

## Sustain

Space or `/piano sustain` toggles sustain. On gives long ringing notes, and turning it off cuts the long notes that are ringing. The state is kept per player until the server restarts.

## Instruments

`/piano sound <name>` or `[` and `]` while playing changes the instrument, and `/piano sound` alone shows the list. The choice is saved per player. A player who has never chosen one plays with `play.default-sound` (default `grand`).

| Name | Instrument |
|---|---|
| `grand` | Grand Piano |
| `classic` | Classic Piano |
| `felt` | Felt Piano |
| `electric` | Electric Piano |
| `harp` | Harp |
| `guitar` | Classical Guitar |
| `xylophone` | Xylophone |
| `musicbox` | Music Box |
| `handpan` | Handpan |
| `vibraphone` | Vibraphone |
| `marimba` | Marimba |
| `kalimba` | Kalimba |
| `pad` | Synth Pad |

## Effects

`/piano effect <name>` chooses the effect, and `/piano effect` alone shows the list. The choice is saved per player. A player who has never chosen one gets `play.default-effect` (default `range`).

| Name | Effect |
|---|---|
| `none` | None |
| `range` | By range, low, middle and high chords each get the effect set in `config.yml` |
| `random` | One of the effects below per chord |
| `cherry` | Cherry Blossom |
| `note` | Notes, colour changes with pitch |
| `sparkle` | Sparkle |
| `snow` | Snow |
| `heart` | Hearts |
| `firefly` | Fireflies |

## Chord condition

When `effect.notes` notes arrive within `effect.window-ms`, the effect appears once in a box around the player. Inside a [stage](stages.en.md) the stage's effect replaces the player's effect.

| Key | Values | Default | Description |
|---|---|---|---|
| `effect.notes` | 1–10 | 3 | Notes required |
| `effect.window-ms` | 20–2000 | 200 | Time the notes must arrive in (ms) |
| `effect.size` | 1–64 | 10.0 | Side length of the box (blocks) |
| `effect.amount` | 0–300 | 40 | Particles per trigger |
| `effect.low` | Effect name | firefly | Low chords with `range` |
| `effect.mid` | Effect name | cherry | Middle chords with `range` |
| `effect.high` | Effect name | sparkle | High chords with `range` |
| `effect.low-max` | 0–127 | 51 | A chord is low when its average MIDI number is at or below this |
| `effect.high-min` | 0–127 | 76 | A chord is high when its average MIDI number is at or above this |

## On the screen

The three plates at the top show the sustain state, the instrument and the effect, and the plate in the middle shows `Stage : stage name ( Player: count )`. The count is the number of players who hear the piano, including the player at the piano: players inside the stage when on a stage, players within 64 blocks otherwise. Outside a stage the stage name is `X`.

## Seat and view

Right-clicking a placed piano seats the character at the keys, and the view leaves the character and stays in one spot. The `\` key goes through over the shoulder, left, right, top, from across and the player's own view, and the chosen view is remembered per player. Closing the screen stands the character up and returns the view. `/piano`, the piano item and marked anvils do not seat the player. Seat and view are turned on and off with `piano.sit`, `piano.camera` and `piano.views` in [config.yml](config/config-yml.en.md).

## Piano lock

A placed piano or a marked anvil is used by one player at a time. Another player who right-clicks it sees "… is playing" and the screen does not open. A placed piano held by an [NPC](npcs.en.md) does not open either, and the NPC's name is shown. `/piano` and the piano item open regardless of the lock, and `piano.bypass` ignores the lock.

The lock is released when the player closes the screen, leaves the server, dies, moves more than 8 blocks from the piano, or changes world. It is also released after `piano.lock-idle-seconds` seconds (default 180) without a key press, and 0 disables the time limit.

## Limits

Ctrl and Alt combinations do not reach the server, and pressing Tab interrupts the input. After 4 seconds without input the plugin reopens the screen.
