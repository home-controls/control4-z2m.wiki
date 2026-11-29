What the extension publishes and takes over MQTT. Each instance's status (`control4/status/<base>`) has a page of
its own: [Instance status](Instance-status).

## Actions

Button gestures are published as `action` = `<button>_<gesture>` (also on
`<base>/<device>/action`, and as Home Assistant device triggers), with the ZHA
names alongside: `action_button`, `action_gesture`, `action_command`
(`remote_button_double_press`, …) and `action_button_id`.

| Gesture | ZHA command |
|---|---|
| `press` | `initial_switch_press` |
| `release` | `remote_button_short_release` |
| `single` / `double` / `triple` / `quadruple` | `remote_button_short_press` / `_double_press` / `_triple_press` / `_quadruple_press` |
| `hold` / `hold_release` | `remote_button_long_press` / `remote_button_long_release` |
| `fast_single` … `fast_quadruple` | `remote_button_fast_short_press` … (taps counted inside the device's tap window, 0.55 s by default) |
| `tap_known` | `remote_button_tap_known` |

Buttons: `top` / `bottom` (APD120, FPD120 and SW120277 paddles), `top` `high`
`medium_high` `medium_low` `low` `off` (fan), `button_1`… (keypads, KC120277,
KD120, DIM1-Z, FS1-Z), `aux_top` / `aux_bottom` (a KD120's wired auxiliary
keypad), `button_1` (ROSW120), `outlet_1` / `outlet_2` (LOZ-5S1-W, LOZ-5D1-W),
and the SR250 / SR260 key names (`select`, `up`, `play`, `watch`, `page_up`, …;
`SR250_BUTTONS` / `SR260_BUTTONS` in
[`src/core/constants.ts`](https://github.com/home-controls/control4-z2m/blob/main/src/core/constants.ts)).

`tap_known` announces each tap the moment it is known to be a tap, not a
hold: on the tap's release for a button already seen sending releases
(keypads, KC120277, APD120 / SW120277 paddles, fan, outlet), at paddle-down
on a DIM1-Z or FS1-Z (its hold sends `hold` / `hold_release` with no
paddle-down before it; on the FS1-Z this is assumed from the DIM1-Z, its
generation, and not yet seen on a unit).
It carries `action_tap_index`, the tap's position in its tap sequence (1 for
the first). A keypad button never seen releasing announces none (the
buttons seen releasing are kept in each device's saved settings, through a
restart), and once one tap of a sequence is not announced (or its release
is lost), none of its later taps is. The
fast counts carry `action_known_taps`: true when every tap of the sequence
was announced.

The tap window is a device option, `tap_window` ([Several coordinators](Several-coordinators#tap-window)).

Other events: `menu_select`,
`menu_cancel`, `motion_wake`, `led_notification_start` / `_end`,
`relay_state_changed`, `contact_state_changed`. On a remote's Control4 events
entity (below), the first three are `remote_menu_select`, `remote_menu_cancel`
and `remote_motion_wake`.

## The event topic

Every action and event is also published to **`control4/event`** (and to
`<base>/control4/event`) as one JSON object, for automations that follow
several devices:

```json
{"ieee": "0x000fff0000123456", "device": "name_6e2a", "model": "KPZ-6B1",
 "action": "button_1_double", "button": "button_1", "gesture": "double",
 "command": "remote_button_double_press", "button_id": 0, "base": "zigbee2mqtt"}
```

(the `action_` prefixes are dropped, so a known tap has `tap_index` and a
fast count `known_taps`; menu events carry their own fields;
`base` is the base topic of the Zigbee2MQTT instance the device is on).
This payload is the contract between the extension and Home Assistant:
`test/fixtures/control4-event.json` holds real button-event payloads, written
and checked by the extension tests. They go into the Home Assistant contract
([Home Assistant](Home-Assistant#the-contract)), and control4-studio's blueprints and packages are
checked to read only their fields.

The same payload, with `event_type` added, also goes to the device's own
topic, **`control4/<ieee>/event`**. With Zigbee2MQTT's Home
Assistant integration on, each Control4 device that has actions gets a
**Control4 events** entity (`event.*`, MQTT discovery under
`<discovery_topic>/event/<ieee>/control4_event/config`, retained, on the
device Zigbee2MQTT created) that listens there. Its event types are the
command names, and the other fields are its attributes (ADR 0005). On an
SR250 / SR260 every event type starts with `remote_`: its keys' commands
already do (`remote_button_short_press`, `remote_button_long_press`,
`remote_button_short_release`), and its other events get it
(`remote_menu_select`, `remote_menu_cancel`, `remote_motion_wake`), so none is
a type Zigbee2MQTT's own event entity has (`experimental_event_entities`
keeps `menu_select` as it is, and `event.received` on the remote would hear
both). `command` keeps its name on both topics. The
config is cleared when the device leaves or is removed, or is set to
`homeassistant: false`.

## The shared namespace

Every Zigbee2MQTT instance running the extension also serves **`control4/…`**,
whatever its own base topic, so Home Assistant can talk to a Control4 device
without knowing which coordinator it is on:

| Topic | |
|---|---|
| `control4/event` | every instance's events (above) |
| `control4/<ieee>/event` | one device's events, with `event_type` (its Control4 events entity listens here) |
| `control4/<ieee>/set`, `control4/<ieee>/set/<key>` | handled as `<base>/<ieee>/set…` by the instance that has the device; the others ignore it |
| `control4/request/<action>` | the bridge requests below; each instance acts on its own devices and answers on `control4/response/<action>` (with its `base`). An instance that has none of the named `devices` stays silent. |
| `control4/status/<base>` | each instance's status, retained ([Instance status](Instance-status)) |
| `control4/handoff/<ieee>/request`, `…/offer`, `…/ack`, `…/done` | between instances only: a device that joined one takes its saved settings, name and options from the one that last had it ([Moving a device](Several-coordinators#moving-a-device)) |

control4-studio's blueprints and packages use only this namespace.

## `/set` keys

Everything in the exposes, plus these command keys (`<base>/<device>/set`
with `{"<key>": <value>}`):

| Key | Devices | Value |
|---|---|---|
| `on_transition`, `off_transition` | dimmers | seconds (also written to the device's ramp table) |
| `set_ramp_rate` | dimmers | `{"index": 1-6 or 8-10, "time_ms": n}` |
| `set_on_ramp`, `set_off_ramp` | dimmers | `{"time_ms": n}` |
| `set_on_off_ramps` | dimmers | `{"on_time_ms": n, "off_time_ms": n}` |
| `set_led_color` | APD120, FPD120, DIM1-Z, SW120277, 4SF120, KC120277, KD120, KP2 / KP3 / KP6 (not the outlets, ROSW120, FS1-Z, Z2IO or remotes) | `{"button_id", "on_red", "on_green", "on_blue", "off_red", "off_green", "off_blue"}` |
| `set_led_mode` | 〃 | `{"button_id", "mode", "behavior", "color_mode"}`. On the c4.dmx models these are LED params 00-02: `mode` is the button wire a push-release LED listens to, `behavior` is the LED mode (`0` programmed, `1` follow load, `2` push-release), and `color_mode` is the load it follows |
| `set_led_all_same_color` | 〃 | `{"num_buttons", "on_red", …, "off_blue"}` |
| `set_all_led_modes` | 〃 | `{"num_buttons", "mode", "behavior", "color_mode"}` |
| `set_led_single_on` | 〃 | `{"button_id", "button_idx", "behavior_on", "behavior_others"}` |
| `led_effect`, `led_status`, `led_stop`, `led_refresh` | keypads, KC120277, KD120, DIM1-Z, APD120, FPD120, SW120277 | as the bridge requests below, for this device. On an APD120 / SW120277, LED 1 (or `top`, `button_1`) is the top LED and LED 2 (`bottom`, `button_2`) the bottom |
| `relay_N_pulse` | Z2IO | any value (the Home Assistant entity sends `"pulse"`): energise relay N, then release it after `pulse_duration` ms; `{"pulse_ms": n}` sets this pulse's length. Both are clamped to 100-5000 ms (default 500) |
| `poll` | Z2IO | any value: read the contacts, relays, temperatures and humidity now |
| `reboot` | DIM1-Z, KC120277, APD120 | `"reboot"`: restart it remotely (`0i c4.dm.rb` on a DIM1-Z, `0i c4.sy.rb` on the others), the **Reboot** button |
| `paddle_local_control` | SW120277 | `ON` / `OFF`: both halves' button behaviour at once (on = top `load_on`, bottom `load_off`; off = both `event_only`) |
| `led_N_bound` | KC120277, KD120 | `true` / `false`: LED N's mode, `push_release` / `programmed` |
| `room_name`, `active_source`, `set_room_info` | remotes | the LCD's two rows (`set_room_info`: `{"room"?, "source"?}`), kept and pushed again at each wake. Set while the remote sleeps (nothing heard from it for 20 s), they wait for its next wake |
| `show_list`, `close_list`, `display_message`, `display_icon`, `gi_icon`, `gi_max_items`, `gi_reply_ep`, `gi_template`, `gi_item_template` | remotes | list menus, pop-up messages and the menu format; see [`src/devices/remote.ts`](https://github.com/home-controls/control4-z2m/blob/main/src/devices/remote.ts) |
| `show_message` | SR260 | `{"message", "icon"?, "seconds"?}` (or the message alone): a pop-up message with an optional glyph, cleared after `seconds` unless a menu is up; an empty message clears it |
| `text_color` | SR260 | the text colour: one RGB332 byte (`c4.zr.tc`; red bits 7-5, green 4-2, blue 1-0), which also sets how bright the text is. Takes `#rrggbb`, `#rgb`, a palette name, `[r, g, b]`, `{"r", "g", "b"}`, or the byte as a number or a decimal string. Input that isn't a colour is refused and the saved colour kept; empty stops re-sending it, and the remote keeps the colour it last got. The published state is the `#rrggbb` the byte shows. A set colour is sent again with every push of the LCD rows. Set while the remote sleeps, or not taken by it, it waits for the next wake instead of failing |
| `c4_model` | all | the model string, when it is not learned yet |
| `c4_identify` | all | send the controller identity now |
| `c4_send` / `send_raw` | all but remotes | `"c4.dmx.led 00 03 ff0000"` or `{"cmd": …, "dst_ep": 1, "type": "s"}` — raw Set (`"type": "i"`: interrupt, `0i`), reply in `c4_reply` |
| `c4_get` / `send_get` | all | as above, as a Get. On a remote, a name that looks like a reset, reboot, firmware, factory or erase command is refused |

The `set_led_*`, `set_*ramp*`, `send_raw` and `send_get` keys are the ZHA quirks'
LED-cluster (0xFC43) and ramp-cluster (0xFC44) commands under the same names and
fields, so `zha.issue_zigbee_cluster_command` calls port one to one.

The stored LED colours in the exposes (`button_N_…_color`, `led_N_…_color`,
`led_top_…_color`, …) write only a colour the LED does not show yet. Setting
`led_brightness` rescales every stored colour and writes the ones that change:
an off LED is black at any brightness, so a keypad with one lit LED costs two
writes, not 24, and setting the brightness it already has costs nothing. A write
still on its way counts as sent, so brightness sets that arrive back to back
(queued automation runs) write each colour once. A colour whose last write did
not go out is written again either way. A device that announces gets its next
colour written whatever it was last sent.

## Bridge requests

`<base>/bridge/request/control4/<action>`, answered on
`<base>/bridge/response/control4/<action>` (`transaction` is echoed):

| Action | Payload |
|---|---|
| `led_effect` | `{"devices"?, "effect", "color", "color2"?, "buttons"?, "speed"? (ms) or "interval"? (s), "count"?, "duration"?, "brightness"?, "priority"?, "restore"?}` — effects: solid, blink, pulse, breathe, chase, bounce, fill, alternate, rainbow, strobe |
| `led_status` | `{"devices"?, "buttons"?, "state"? (ok, on, off, idle, info, warning, alert, error, unavailable, unknown) or "color"?, "effect"?, "interval"?, "brightness"?, "pressed_color"?, "pressed_brightness"?, "clear"?}` - `buttons`: LED numbers (`"1,3"`), or button names as c4_device numbers its buttons (`"button_2"`; a paddle's `top` / `bottom` too), which the extension maps to the button's LED: on a KP3 / KP6 `button_N` is LED N, on a KC120277 it is the first slot of its pair (`button_numbering: pairs`, LED 2N-1) or slot N (`slots`), on a DIM1-Z button 1 is the top paddle; both can mix in one call. `pressed_color`: what a keypad / KC120277 button shows while pressed (default: its status colour; the DIM1-Z has none). On a DIM1-Z the paint waits until the load has stopped fading. After Zigbee2MQTT starts, only LEDs a status, a clear or an effect has named since are painted; the others keep what they show. An LED is sent only when its colour changes, so a repeated status costs no Zigbee frame: a frame that did not go out is sent again with the next `led_status`, and a DIM1-Z is read back (`c4.dm.is`) after a paint that wrote something, and again at each `led_status` until a read-back confirms it. A device that announces (back after a power cut or a reboot) has its status LEDs repainted 20-30 s later. |
| `led_stop` | `{"devices"?, "restore"?}` |
| `led_refresh` | `{"devices"?}` — re-send the status colours, changed or not |
| `set_model` | `{"device", "model"}` |
| `stats` | `{}` — per device: messages `sent` / `failed`, `last_failure_s`, `last_rx_s` (seconds since its last unicast), `keepalive_failures`; link-wide: `route_refreshes` the extension asked for, frames awaiting delivery (`tx_in_flight`, at most 4 apart from load commands) and frames waiting to go (`tx_waiting`); LED transmit queue |
| `republish` | `{}` — tells Zigbee2MQTT that every Control4 device's exposes changed, so Home Assistant discovery and `bridge/devices` follow a converter saved through `bridge/request/converter/save` (the save re-resolves the definitions but sends no discovery for them; Zigbee2MQTT's dev branch republishes `bridge/devices` after it since PR 33389, but still no discovery). Answers `{"devices": n}`, the number of devices. |

`devices` takes IEEEs or friendly names. **No `devices` key means every
Control4 device with an LED engine** (the keypads, KC120277, KD120, DIM1-Z,
APD120 / FPD120 and SW120277); an explicit empty list means none. Colours are palette
names (off, white, warm_white, red, orange, amber, yellow, lime, green, teal,
cyan, blue, purple, magenta, pink), `#rrggbb` or `[r, g, b]`. Buttons are
1-based, top first: `"all"`, `3`, `"1,3"` or `[1, 3]`.
