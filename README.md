# blueferry-plugins-index

The curated plugin list that [BlueFerry](https://github.com/erikwb/blueferry)
shows in its plugin store (Settings > Plugins, the terminal client and
`blueferry plugins available`). BlueFerry reads `plugins-index.json` from

    https://raw.githubusercontent.com/joshii-h/blueferry-plugins-index/main/plugins-index.json

Other indexes can be added with `blueferry plugins index add URL`.

This is a community repository, maintained by [joshii-h](https://github.com/joshii-h).
It is not part of BlueFerry itself.

## Plugins

| Plugin | What it does | Version |
| --- | --- | --- |
| [Immich photos](https://github.com/joshii-h/blueferry-plugin-immich) | Recent photos and videos from your own Immich server in BlueFerry's Photos tab. | `v0.4.1` |
| [iOS Shortcuts bridge](https://github.com/joshii-h/blueferry-plugin-shortcuts) | Clipboard, links and battery from your iPhone through iOS Shortcuts, set up with a QR code. | `v0.4.1` |
| [Calendar](https://github.com/joshii-h/blueferry-plugin-calendar) | Your CalDAV agenda or iCal links (Google Calendar without sign-in) on BlueFerry's phone card. | `v0.4.1` |
| [WebDAV files](https://github.com/joshii-h/blueferry-plugin-webdav) | Send files to and list uploads on WebDAV or Nextcloud. | `v0.3.1` |
| [LocalSend](https://github.com/joshii-h/blueferry-plugin-localsend) | Send and receive files and texts with LocalSend devices right from the phone card, without the LocalSend app. | `v0.4.1` |
| [AirPods](https://github.com/joshii-h/blueferry-plugin-airpods) | Battery levels of your own AirPods and Beats (left, right, case) on the phone card, read passively from what they broadcast. | `v0.1.1` |
| [Apple Watch](https://github.com/joshii-h/blueferry-plugin-watch) | Battery level of an Apple Watch paired with this computer on the phone card, from its Bluetooth Hands-Free battery indicator (needs oFono). Optionally the exact level and charging state through the linked iPhone, by cable or Wi-Fi. | `v0.1.0` |
| [iPhone charging](https://github.com/joshii-h/blueferry-plugin-iphone-charging) | Your own iPhone's exact battery level and whether it is charging, fully charged or only plugged in, on the phone card; read from the linked iPhone over the cable or Wi-Fi. | `v0.3.0` |

`plugins-index.json` is the source of this table.

## Your plugin here

Plugins by other authors are welcome: open a pull request that adds your
entry to `plugins-index.json` and a row to the table above.

- The plugin lives in a public Git repository reachable over https and has a
  release tag; `ref` names that tag.
- It follows BlueFerry's plugin contract
  ([PLUGINS.md](https://github.com/erikwb/blueferry/blob/main/PLUGINS.md))
  and installs with `blueferry plugins install URL`.
- Its README says what it does, what it needs, and what data leaves the
  computer.
- `description` is one plain sentence; `capabilities` matches the manifest.

A listing is not a security review: plugins run with the user's permissions,
and BlueFerry shows source, tag, commit and command before every install.

For writing plugins, see
[blueferry-plugin-kit](https://github.com/joshii-h/blueferry-plugin-kit)
(shared helpers and test doubles) and the plugins above as examples.

## Format

```json
{"version": 1, "plugins": [
  {"id": "io.example.plugin", "name": "Name", "description": "One sentence.",
   "repo": "https://github.com/me/blueferry-plugin-x", "ref": "v1.0.0",
   "capabilities": ["photos"], "icon": "folder-pictures", "emoji": "",
   "screenshot": "", "min_blueferry": "0.8", "api_version": 1}
]}
```

- `repo` must be an https Git URL; `ref` a release tag. An entry with
  `"ref": null` is listed as "coming soon" and cannot be installed.
- `icon` is a freedesktop icon name; `emoji` an alternative.
- BlueFerry treats the index as untrusted: it validates every field, shows
  text as plain text, and installs nothing without asking. Before a plugin
  is installed BlueFerry shows its source, tag, commit, capabilities and
  the command it will run.
