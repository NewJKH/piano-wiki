# FAQ

## The resource pack is not applied. The keyboard is not shown.

The keyboard, the sounds and the piano model are all in the resource pack, and the keyboard is not shown unless the pack is applied on the client. How the pack is applied is in [Installation](getting-started/install.en.md).

## The resource pack is not applied on a server with ItemsAdder.

With `resource-pack.itemsadder-auto-zip` at `false` the plugin does not run the zip step, and `iazip` is run in the console by hand. `/piano iaexport` exports the resource pack to the ItemsAdder folder again.

## There is no sound.

Piano sounds follow the "Jukebox/Note Blocks" slider in the Minecraft volume settings. The instrument sounds are in the resource pack, and there is no sound unless the pack is applied.

## The keyboard is cut off at the edge of the screen.

A lower GUI Scale in the Minecraft video settings fits the keyboard on the screen.

## Pressing keys makes no sound.

The keys are read as English letters and digits, and key presses are not received while a Korean input method is active. The Korean/English key switches to English input.

## The music cannot be heard outside a stage.

This is the intended behaviour. Sounds and effects inside a stage reach only the people inside it, and an audience area inside the stage area hears them too.

## An NPC cannot be heard.

An NPC outside a stage is heard only within `range` blocks (default 32). `/piano npc range <name> <blocks>` changes the value. An NPC does not play without a free placed piano within its search radius (default 16 blocks).

## It says "<name> is playing" and the piano does not open.

A placed piano is used by one person at a time, and a piano held by an NPC does not open either. The lock is released when the player closes the screen, moves more than 8 blocks away, or presses no key for `piano.lock-idle-seconds` seconds. A piano held by an NPC is released when the NPC stops.

## How is the language changed?

A language code in `general.language` in `config.yml` is applied with `/piano reload`, and with `auto` each player gets their client language. The texts are edited in the [language files](config/lang.en.md) of the `plugins/Piano/lang/` folder.

## It says "You do not have permission".

The message names the required permission in brackets. Change the default holder of that permission in the `permissions` section of `config.yml`, or grant it with a permission plugin. The list is in [Permissions](permissions.en.md).

## A change to permissions has no effect.

An edit to `config.yml` is applied with `/piano reload`. A value other than `everyone`, `op` or `none` is rolled back and logged to the console. A permission granted or removed in a permission plugin takes precedence over the `permissions` defaults.

## Commands cannot be used on another player.

A command with another player in `[player]` checks `piano.others` (default OP) instead of the command's own permission.
