There are two ways to put control4-z2m on a Zigbee2MQTT instance. Both install the same two files from a
[GitHub release](https://github.com/home-controls/control4-z2m/releases), and both need Zigbee2MQTT's settings
below first.

| | With Control4 Studio | By hand |
|---|---|---|
| **Works with** | Zigbee2MQTT on the same MQTT broker as Home Assistant | Any Zigbee2MQTT |
| **Installs and updates** | Every instance from one page, without restarting Zigbee2MQTT | One instance at a time: copy two files, restart |
| **Checks** | The files against the release's `SHA256SUMS`, then that each instance runs the new build; puts the old files back if not | What you check yourself |

The requirements: **Zigbee2MQTT 2.x** on an **Ember coordinator** (Silicon Labs EFR32: SkyConnect / ZBT-1, Sonoff
ZBDongle-E, …) with `serial.adapter: ember`. Older EmberZNet firmware (before 7.4, e.g. EM35x NCPs on EZSP 8) works
through the legacy `serial.adapter: ezsp` driver. zstack (TI), deCONZ and zigate are **not** supported: the extension
logs an error and stays passive there.

## First: Zigbee2MQTT's settings

Make sure each instance's `configuration.yaml` has

```yaml
serial:
  adapter: ember
advanced:
  enable_external_js: true
```

With `enable_external_js` off, Zigbee2MQTT loads nothing from
`external_extensions/` or `external_converters/`, and its API for saving
them (`bridge/request/extension/save`, `converter/save`) is gone too; the log
says `External JS (converters/extensions) is disabled`. A fresh install of
Zigbee2MQTT 2.11 or later writes it off, so set it by hand. A
`configuration.yaml` without the key has it on. Restart Zigbee2MQTT after
changing either setting.

## With Control4 Studio

[Control4 Studio](https://github.com/home-controls/control4-studio) is the Home Assistant add-on from
control4-studio; [its README](https://github.com/home-controls/control4-studio#install) says how to add it. Its
**Zigbee2MQTT** tab lists every Zigbee2MQTT instance on the broker with its Zigbee2MQTT version, the control4-z2m
release it runs and any problem it reports, and shows a badge when a newer release is out.

1. Pick a release. Release candidates are marked: they are for testing.
2. **Install** puts control4-z2m on an instance that doesn't have it yet. **Update** updates one instance, or every
   instance that runs control4-z2m. Each asks first.

Studio downloads the release's two files from GitHub and checks them against its `SHA256SUMS`. Then, one instance at
a time, it saves the converter and then the extension through Zigbee2MQTT's own API
(`bridge/request/converter/save`, then `extension/save`). Zigbee2MQTT loads them in place, a hot-load (below),
while it and the coordinator keep running. An update counts only when the instance's
[status](Instance-status) reports the new build with no new problem. If it doesn't within a minute or so, Studio puts
back the files the instance had (on a first install, removes them) and stops before the next instance.

It needs Home Assistant's MQTT integration on the same broker as Zigbee2MQTT, and `enable_external_js` on in each
instance: one with it off is listed but left alone. Studio's own guide,
[Zigbee2MQTT: keeping control4-z2m up to date](https://github.com/home-controls/control4-studio/blob/main/control4_studio/DOCS.md#zigbee2mqtt-keeping-control4-z2m-up-to-date),
has the rest.

## By hand

1. Put the two files into the Zigbee2MQTT data directory, keeping the folder names:

   ```
   <data>/external_extensions/control4.mjs
   <data>/external_converters/control4.mjs
   ```

   `<data>` is the folder holding `configuration.yaml`. In the Home Assistant
   add-on that is `/config/zigbee2mqtt` (seen from the Samba / File editor
   add-ons as `config/zigbee2mqtt` or `homeassistant/zigbee2mqtt`).

   The files come from the [GitHub releases](https://github.com/home-controls/control4-z2m/releases).
   Each release is a version, tagged `v<version>` and titled "control4-z2m
   <version>"; the instance's [status](Instance-status) reports that version, and the
   build its notes name, once it runs those files. A release holds:

   | Asset | |
   |---|---|
   | `control4-z2m.zip` | both files under their folder names: unzip it into `<data>` |
   | `control4-extension.mjs` | save it as `<data>/external_extensions/control4.mjs` |
   | `control4-converter.mjs` | save it as `<data>/external_converters/control4.mjs` |
   | `SHA256SUMS` | the SHA-256 of each of the three |

   The newest release is always at
   https://github.com/home-controls/control4-z2m/releases/latest/download/control4-z2m.zip.
   Copying the two files from a checkout's `dist/` works as well: `dist/` holds
   the last release's build, or run `npm run build` first for a change that
   isn't released yet.

2. Restart Zigbee2MQTT. The log shows
   `Control4: extension started: first start since Zigbee2MQTT started (control4-z2m <version>, ember, N devices, store …/control4/control4.json)`,
   and the instance's [status](Instance-status) shows its version and build with no `problems`.

To update, copy both new files over the old ones, from one release or one
checkout, and restart. The status then shows the release's build, or the build
`node tools/build-id.mjs` prints for that checkout's `dist/`.

## A build that isn't a release

Control4 Studio installs releases only. To push a checkout's `dist/` to every
instance on a site without restarting any of them, run `tools/deploy.mjs`
against that site's Home Assistant (try `--dry-run` first):

```
HA_URL=http://<ha-host>:8123 HA_TOKEN_FILE=token.txt node tools/deploy.mjs --dry-run
HA_URL=http://<ha-host>:8123 HA_TOKEN_FILE=token.txt node tools/deploy.mjs
```

It pushes both files the way Studio does: one instance at a time, through
Zigbee2MQTT's own API, proven by the build in the instance's status, and undone
(with the run stopped) when a push isn't proven. An instance already on the
build is skipped. One with `enable_external_js` off, or without the two files,
is only listed: install it by hand as above. The run ends with a table of each
instance's build before and after.

## Either way

Settings the extension keeps (learned models, LED colours, fades, paddle
options, Z2IO mode, …) live in `<data>/control4/control4.json`. An update, by
either route, leaves them alone.

A hot-load, whether from Control4 Studio, `tools/deploy.mjs` or a save on
Zigbee2MQTT's Extensions page, leaves the radio quiet. The devices already
running skip the work a restart does for each of them: keypad identity sends,
the start-up state reads, Z2IO set-up and remote commissioning. A device that
joins, rejoins or announces after the hot-load still gets its own, and a DIM1-Z
whose settings were never read still has them read
([A DIM1-Z's settings come from the dimmer](Supported-devices#a-dim1-zs-settings-come-from-the-dimmer)). The log line
`Control4: extension started: …` says which kind of start it was
(`first start since Zigbee2MQTT started`, or `hot-load, without the start-up
identity sends, …`). A build that changes that start-up work applies it at the
next restart.

Next: [Pairing](Pairing).
