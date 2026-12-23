# Playing

The piano screen is the anvil screen, and while it is open typed characters are read as keys.
Play with English input.

## Opening and closing

| Action | How |
|---|---|
| Open | `/piano`, right-click with the piano item, right-click a placed piano, right-click a marked anvil |
| Close | ESC, `/piano close` |

The inventory is stored away while the piano is open and returns on close.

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

## Keys and notes

Layout in the default state (C2–C7).

| Octave | C | C# | D | D# | E | F | F# | G | G# | A | A# | B |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2 | `1` | Shift+`1` | `2` | Shift+`2` | `3` | `4` | Shift+`4` | `5` | Shift+`5` | `6` | Shift+`6` | `7` |
| 3 | `8` | Shift+`8` | `9` | Shift+`9` | `0` | `q` | Shift+`q` | `w` | Shift+`w` | `e` | Shift+`e` | `r` |
| 4 | `t` | Shift+`t` | `y` | Shift+`y` | `u` | `i` | Shift+`i` | `o` | Shift+`o` | `p` | Shift+`p` | `a` |
| 5 | `s` | Shift+`s` | `d` | Shift+`d` | `f` | `g` | Shift+`g` | `h` | Shift+`h` | `j` | Shift+`j` | `k` |
| 6 | `l` | Shift+`l` | `z` | Shift+`z` | `x` | `c` | Shift+`c` | `v` | Shift+`v` | `b` | Shift+`b` | `n` |
| 7 | `m` | | | | | | | | | | | |

Middle C (C4, MIDI 60) is `t`.

## Shift and prefix keys

- Shift on an E or B key is ignored.
- `,` and `.` apply to the next note only.
- A prefix key expires after 1 second.
- Notes outside the 88-key range (A0–C8, MIDI 21–108) make no sound.

| Octave state | Plain | `,` prefix | `.` prefix |
|---|---|---|---|
| `-` twice (−2) | A0 – C5 | A0 – C3 | C1 – C6 |
| `-` once (−1) | C1 – C6 | A0 – C4 | C2 – C7 |
| Default (0) | C2 – C7 | A0 – C5 | C3 – C8 |
| `=` once (+1) | C3 – C8 | C1 – C6 | C4 – C8 |

In the default state A0 is `,` then `6` and C8 is `.` then `m`.

## Sustain

Toggle with Space or `/piano sustain`.

| State | Note |
|---|---|
| On | Long ringing note |
| Off | Short note |

- Turning it off cuts the long notes that are ringing.
- The state is saved per player.
- The server cannot see key releases.

## Instruments

Change with `/piano sound <name>` or with `[` / `]` while playing.
`/piano sound` alone shows the list.
The chosen instrument is saved on the player, and a player who has never chosen one uses `play.default-sound` (default `grand`).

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

Choose with `/piano effect <name>`.
`/piano effect` alone shows the list.
The chosen effect is saved on the player, and a player who has never chosen one uses `play.default-effect` (default `range`).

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

A single note does not trigger the effect.
When `effect.notes` notes arrive within `effect.window-ms`, particles appear once in a box around the player.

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

Inside a [stage](stages.en.md) the stage's effect replaces the player's effect.

## On the screen

| Place | Content |
|---|---|
| Three plates at the top | Sustain state, instrument, effect |
| Plate in the middle | `Stage : stage name ( Player: count )` |
| Keyboard | The key just pressed is drawn pressed |
| Below the keyboard | Control key hints |

- Outside a stage it reads `Stage : X`.
- The count is the number of players who hear the piano, including the player at the piano.
- On a stage it counts the players inside the stage, and outside a stage the players within 64 blocks.

## Seat and view

Right-clicking a placed piano seats the player at the keys and the view slowly circles the piano.
Closing the screen stands the player up and returns the view.

- While the view circles, the player sees a copy of their own character on the seat and other players see the real character.
- `/piano`, the piano item and marked anvils do not seat the player.
- The settings are `piano.sit` and `piano.camera` in [config.yml](config/config-yml.en.md).

## Piano lock

A placed piano or a marked anvil is used by one player at a time.

- Another player who right-clicks sees "… is playing" at the bottom of the screen.
- The piano also stays closed while a playing NPC is within 2.5 blocks of its centre.
- Playing opened with `/piano` or the piano item is not affected by the lock.
- Permission `piano.bypass` opens a piano that someone else is using.

The seat is released in these cases.

| Case | Condition |
|---|---|
| Screen closed | ESC, `/piano close` |
| Player quits | |
| Player dies | |
| Player moves away | More than 8 blocks from the piano, or another world |
| No key pressed | No note for `piano.lock-idle-seconds` seconds (default 180, 0 disables) |

## Limits

- Ctrl and Alt combinations do not reach the server.
- Pressing Tab interrupts the input.
- After 4 seconds without input the plugin reopens the screen.
- Notes played from the keyboard always have maximum velocity (127).
