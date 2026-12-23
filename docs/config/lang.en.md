# Language files

Every text of the plugin comes from `plugins/Piano/lang/<code>.yml`: chat, the action bar, the admin screen, item names, console logs and the comments in config files. The bundled languages are Korean (`ko_kr`), English (`en_us`), Japanese (`ja_jp`) and Simplified Chinese (`zh_cn`); Japanese and Simplified Chinese are machine-translated. The file name is the language code, and the encoding is UTF-8.

## Choosing the language

The language is set in `general.language` in [config.yml](config-yml.en.md). With `auto` each player gets their client language, and with a language code every player and the console use that language.

With `auto`, when no file matches the client language, the first two letters of the code decide: `ko` uses `ko_kr`, `ja` uses `ja_jp`, `zh` uses `zh_cn`, and any other code uses `en_us`. The server language, used for console logs, replies to console commands and file comments, is with `auto` `ko_kr` when the server's Java default language is Korean and `en_us` otherwise.

## Format

```yaml
piano.err.no-song: '<err>No such song.'
piano.auto.started: '<ok>Auto play: {0} ({1} notes)'
piano.model.lore:
  - '<gray>Right-click a block to place'
  - '<gray>Sneak and punch to pick up'
```

| Item | Content |
|---|---|
| Key | A dotted name. Do not change it |
| Value | [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format. Examples: `<gold>`, `<bold>` |
| `{0}`, `{1}` | Places the plugin fills in. The order may change. A removed place drops that value |
| Several lines | A list (`- '…'`) or `\n` inside the string |
| The character `<` | A `<` that is not a tag is written `\<`. Example: `'<use>/piano sound \<name>'` |

Screen titles, console logs and file comments are output as text without tags, and colours are not applied.

## Shorthand tags

Shorthand tags are replaced by the MiniMessage tags below before parsing. A title is wrapped as `<head>Title</head>`.

| Shorthand tag | Replaced by | Use |
|---|---|---|
| `<ok>` | `<green>✔ ` | Success |
| `<err>` | `<red>✖ ` | Failure |
| `<hint>` | `<dark_gray>  › <gray>` | Grey note line |
| `<head>` | `<dark_gray>━━ <gold><bold>` | Start of a title |
| `</head>` | `</bold><dark_gray> ━━` | End of a title |
| `<li>` | `<dark_gray> • <yellow>` | List line |
| `<k>` | `<gray>` | Name of a value |
| `<v>` | `<white>` | Value |
| `<cmd>` | `<aqua>` | Command |
| `<use>` | `<dark_gray> ▸ <aqua>` | Usage line |

## Applying changes

Edited, added and deleted language files are applied with `/piano reload`. A file that fails YAML parsing is not loaded: `lang/<file>: …` is logged to the console, and that language uses the built-in texts.

## Missing keys

A key missing from the file uses the built-in text. A key missing from both the file and the built-in texts is shown as the key name, and `lang: missing key <key>` is logged to the console. New keys from a plugin update are appended to the end of the four bundled language files under the comment `# added by Piano <version>`, and existing keys and values are not changed. New keys are not appended to language files you added.

## Adding a language

1. Copy `plugins/Piano/lang/en_us.yml`.
2. Save it under the Minecraft client language code in lower case, such as `fr_fr.yml`.
3. Translate the values and keep the key names, the `{0}` places and the tags.
4. Save and run `/piano reload`.

With `general.language` at `auto`, the file applies only to players whose client language equals that code exactly: with only `fr_fr.yml`, a player whose client is `fr_ca` gets `en_us`. A language code in `general.language` applies it to every player. A key missing from the file is shown in the `en_us` text.
