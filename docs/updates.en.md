# Updates

## Update notice

The plugin checks for a new version and tells the console and the admins when there is one.
It does not download or install the new version.

## When it checks

| Time | Action |
|---|---|
| 10 seconds after the plugin is enabled | First check |
| Every 6 hours after that | Repeated check |

A release counts as new only when its version is higher than the running version.
A failed check tells nothing and the next check tries again.

## Who is told

| Who | When | What |
|---|---|---|
| Console | Once, when a new version is first found | Running version, new version, release address |
| Online OPs and players with `piano.admin` | When a new version is first found | Chat notice |
| OPs and players with `piano.admin` | 4 seconds after joining | Chat notice |

The chat notice contains:

- The title "Piano update" with the running version and the new version
- The first 4 non-empty lines of the release notes
- A line that opens the download page

The join notice appears on every join until the new version is installed and the server restarted.

## Settings

The two keys below are in [config.yml](config/config-yml.en.md) and not on the `/piano admin` settings screen.
Run `/piano reload` after editing a value.

| Key | Values | Default | Description |
|---|---|---|---|
| `update.check` | true, false | true | Checks for a new version. With false no request is sent |
| `update.notify-ops` | true, false | true | Chat notice to OPs and players with `piano.admin`. With false only the console line |

## Information sent

The check is one GET request that reads the release information.
No server information is sent, and the request contains no server identifier, address, port, player count or player name.

## How to update

1. Replace the old jar in the `plugins` folder with the new jar.
2. Restart the server.

| Item | After the update |
|---|---|
| `config.yml` | Existing keys and values kept |
| Bundled language files in the `lang` folder | New keys appended to the end of the file. Edited values kept |
| Language files you added | Unchanged. Missing keys are shown in `en_us` |

How new keys are appended is in [Language files](config/lang.en.md).
