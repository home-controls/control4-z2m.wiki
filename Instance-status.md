Every instance publishes its status, retained, on **`control4/status/<base>`**
when it starts and every minute:

```json
{"base": "zigbee2mqtt", "at": "2026-10-26T20:15:00.000Z", "version": "0.2.0", "build": "bc2a0ed1fda7",
 "contract": 1, "problems": [],
 "totals": {"sent": 1520, "failed": 3, "route_refreshes": 1, "led_queue": 0},
 "traffic": {"frame_check": "armed", "last_frame_s": 4},
 "unreachable": []}
```

- `version`: the release version of the files the instance loaded (`package.json`'s;
  `dev` when run from source). Home Assistant shows it, with the build, as the
  software version of the status entities.
- `build`: a hash of the two files the instance loaded, so instances with the
  same build run the same code. `node tools/build-id.mjs [<dir>]` prints the
  build of a checkout's `dist/` (or of a data directory's two files); `null`
  while the converter isn't loaded.
- `contract`: the number of the `control4/event` payload this build sends; it
  changes only when a field is added, dropped or changes meaning.
- `problems`: empty when all is well, otherwise any of

  | Problem | |
  |---|---|
  | `no_radio` | the coordinator isn't driven by the `ember` (or legacy `ezsp`) adapter, so the extension stays passive |
  | `interview_hook`, `ping_hook` | a herdsman hook did not install (typically after a Zigbee2MQTT update): new Control4 devices may show "interview failed", or offline with availability on |
  | `converter_missing` | the converter file isn't loaded |
  | `converter_api` | the two files come from checkouts whose extension and converter can't work together: copy both from one |
  | `no_frames` | no Control4 frame has come through Zigbee2MQTT for 30 minutes, so Control4 buttons go unheard. Zigbee2MQTT has stopped handing the frames to the extension (a herdsman, coordinator firmware or adapter change?). It clears on the next frame. Watched only while the instance has a router that answers Gets (a DIM1-Z, APD120, SW120277 or KC120277, or any other router that has answered a Get since Zigbee2MQTT started, such as a KD120 or FPD120 once its settings are read): keepalive makes those answer within ~22 minutes, while keypads and remotes alone can be quiet for hours. |
  | `sends_failing` | the last 5 sends got no delivery confirmation (no `messageSent` from herdsman), so commands to Control4 devices aren't getting through, or aren't being confirmed. It clears at the next confirmation. A dead device doesn't trip it: its sends come back confirmed as undelivered. |
  | `devices_unreachable` | a router that answers Gets (as for `no_frames`: a DIM1-Z, APD120, SW120277, KC120277, or another that has answered one) has answered none of its last 3 keepalives, so commands to it are lost; `unreachable` names it. It may still have power, work from its own paddles, check in every hour and acknowledge what is sent to it at the radio level, while its Control4 firmware answers nothing. A paddle press does not bring it back; a reboot does. A DIM1-Z, KC120277 or APD120 is normally rebooted remotely as it is listed (at most 3 times a day, an hour or more apart; see [A DIM1-Z can be rebooted remotely](Supported-devices#a-dim1-z-can-be-rebooted-remotely)); otherwise, or if it stays listed, press its Reboot button, tap the top paddle 15 times, or cut its power. It clears on the first frame it sends directly. It shows about 40 minutes after the device goes silent (keepalive starts at 20 minutes quiet and pokes every 10), or about 4 minutes after it re-joins without answering ([Re-joins](Availability-and-recovery#re-joins)). |

  Each one logs an error when it starts and an info line when it clears.

- `totals`, since Zigbee2MQTT started: messages `sent` to Control4 devices,
  `failed` sends, the `route_refreshes` the extension asked for, and the LED
  transmit queue (`led_queue`) at that moment.
- `traffic`: whether `no_frames` is watched on this instance (`frame_check`:
  `armed` or `off`), and the seconds since the last Control4 frame
  (`last_frame_s`, `null` before the first).
- `unreachable`: the devices behind `devices_unreachable`, quietest first, each
  as `{"ieee", "name", "model", "quiet_min"}`; `quiet_min` is the minutes since
  it last sent anything directly, counted from the start if it hasn't since.
  A DIM1-Z the extension has rebooted remotely since then also has
  `reboot_min`, the minutes since the last reboot.
  The status is published again as soon as a device joins or leaves the list.

## In Home Assistant

With Zigbee2MQTT's Home Assistant integration on, the same numbers appear as
diagnostic entities on that instance's **Zigbee2MQTT Bridge** device: Control4
problem (the codes in its `problems` attribute), build, contract, messages sent,
failed sends, route refreshes and LED queue. They go unavailable three minutes
after the last status, so an instance whose extension stopped, or never loaded,
does not look healthy.

To be told rather than having to look, deploy control4-studio's `packages/control4_instances.yaml`.
It needs neither c4_device nor the dispatcher. It raises one persistent
notification per instance, `control4_instance_<base>`, while that instance
reports any of the problems above, or once its last status is more than
5 minutes old. An ordinary Zigbee2MQTT restart stays under that. The notice
names the instance and what is wrong, and it clears by itself once neither holds.

It checks every 5 minutes, and at once when an instance's problems change or an
instance comes or goes. It dismisses only a notice it raised. For the first
5 minutes after Home Assistant starts (or the automation is reloaded), no status
counts as a silence: after a restart of the whole box the broker hands over
the retained status from before it, which can be many minutes old, until
Zigbee2MQTT publishes a fresh one. A reported problem is raised at once, start
or not.

`sensor.control4_instances` holds each instance's latest status (attribute
`instances`), its problems alone (`problems`, which changes only when they do)
and the instances whose notice is up (`raised`).

## Retiring a coordinator

Publish an empty retained message to
`control4/status/<base>`. HA then forgets that instance and its notice goes:

```
mosquitto_pub -h <broker> -t control4/status/<base> -r -n
```
