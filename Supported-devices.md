Models marked **untested** run on code written from notes, with no unit to try it on. To test one, or a model
that isn't listed, follow [Testing a device](Testing-a-device): it says what to do and what to send back.

| Model (also matches) | Kind | Highlights |
|---|---|---|
| C4-APD120 (-B, -W) | Adaptive phase dimmer | light, on/off fades, hardware fades for a `transition`, ramp table, dm.tv limits, cold start, settings read from the dimmer, button behaviour per paddle half, multi-click times, top and bottom LEDs (colours, mode, LED engine), ambient light, power, voltage, current, energy, dimming phase, fault, reset reason, TX power, Reboot button and automatic reboots |
| C4-DIM1-Z (-B, -W, -AL), DIMZ-1B1 | Dimmer | light, fades, hardware fades for a `transition`, ramp table, dm.tv limits, cold start, paddle local control, 4 LED colours, LED engine, settings read from the dimmer, Reboot button and automatic reboots |
| C4-SW120277 (-B, -W) | Switch | on/off, button behaviour per paddle half, multi-click times, top and bottom LEDs (colours, mode, LED engine), ambient light, power, voltage, current, energy, fault, reset reason, TX power. **Untested**: built from the ZHA-era notes, no unit available to verify on (issue [#14](https://github.com/home-controls/control4-z2m/issues/14)) |
| C4-FS1-Z | Switch | on/off |
| C4-4SF120 | Fan speed controller | fan on/off + speed 1–4 |
| LOZ-5S1-W | Dual outlet | `state_l1` / `state_l2`, outlet buttons (`outlet_1` / `outlet_2`) |
| LOZ-5D1-W | Dual dimmable outlet | a light per outlet (`state_l1` / `brightness_l1`, `state_l2` / `brightness_l2`), hardware fades for a `transition`, outlet buttons (`outlet_1` / `outlet_2`). **Untested**: built from other projects' notes |
| C4-V-ROSW120 | Receptacle outlet switch | on/off (read back after each command: it never reports), its button (`button_1`). **Untested** |
| C4-KC120277 (-B, -W), KPZ-6B1-C | Configurable keypad | the fitted buttons only (learned, or the `button_layout` option), per-button idle/pressed colours and LED mode, LED engine, backlight colour and brightness, multi-click times, ambient light, reset reason, TX power, Reboot button and automatic reboots |
| C4-KD120, C4-KD277, C4-KD240 | Keypad dimmer | the APD120's light and settings plus the KC120277's keypad, each button's behaviour toward the load (`button_position_N_behaviour`; every button toggles from the factory), a wired auxiliary keypad as `aux_top` / `aux_bottom`, hardware fades for a `transition`, settings read from the device, ambient light, power, voltage, current, energy, dimming phase, fault, reset reason, TX power. **Untested**: built from other projects' notes, no unit to verify on |
| C4-FPD120 | Forward phase dimmer | as the APD120 (another project runs it on the same definition). **Untested** |
| KPZ-3B1 / C4-KP3-Z (-B, -W, -AL, -BL, -x), KPZ-6B1 / C4-KP6-Z (-B, -W, -AL, -BL, -x) | Keypads | per-button idle/pressed colours, LED engine |
| C4-KP2-Z | Keypad | as the KP3-Z, two buttons. **Untested** |
| C4-Z2IO-ZP | Contact / relay I/O | io_mode, relays, pulses, contacts, temperatures, humidity |
| C4-SR250B (C4-SR250) | LCD remote | buttons, battery, room name / active source on the LCD, list menus, display messages |
| C4-SR260 | LCD remote | as SR250 plus glyphs, `show_message` and the text colour (`text_color`) |

A model not in this table pairs as a generic **C4-Zigbee** device ([Pairing](Pairing)); what is known about the
models people have asked for is in [Unsupported models](Unsupported-models).

## Every model

### Hardware fades

A `transition` sent to a DIM1-Z, APD120, FPD120 or KD120
(for example `light.turn_on` with `transition: 30`) is one `0i c4.dm.rtl` frame:
the dimmer fades itself for exactly that long, at any length. Without a
`transition` the dimmer uses its own stored fades, as before. The target is held
to the dimmer's min and max brightness, and a transition sent mid-fade is timed
from where the load has got to. One exception: a turn-on from off on a dimmer
with a cold start set uses the level command, because a hardware fade skips the
cold start (tested on a DIM1-Z). A LOZ-5D1-W fades each outlet the same way
(`0i c4.dm.rtl <outlet> …`, up to an hour); without a `transition` it is sent
the level (`c4.dm.tv`). Only the DIM1-Z and APD120 have been tested.

### A command in the first seconds

Zigbee2MQTT takes MQTT commands a few
seconds before the extension is running. A /set or /get in that window now
waits up to 15 s for it, so an automation's command right after a restart isn't
lost.

## DIM1-Z

Everything probed and tested on the DIM1-Z is in the [DIM1-Z capability map](DIM1%E2%80%90Z-capability-map).

### Low-wattage loads on a DIM1-Z

The DIM1-Z is rated for loads of 25 W and
up; a lighter LED load can flicker at the bottom of the range or fail to start
at a low level. Raise `min_brightness` until the low end stops flickering. If
the light does not come on cleanly from off, set `cold_start_level` above
`min_brightness` and `cold_start_time` to a few hundred ms (40 % for 500 ms,
with min brightness at 20 %, fixed a light LED load): turned on from off, the
dimmer starts at that level, holds it, then goes to the level asked for. Both
are 0 (off) from the factory.

### A DIM1-Z's settings come from the dimmer

About 30 s after Zigbee2MQTT
starts (or the extension hot-loads), after the start-up state reads, each DIM1-Z
whose settings were never read has them read once: default-on brightness, both
fades and paddle local control from `c4.dm.is`, the rest from its `c4.dm.tv`
slots. Its entities then show what the dimmer holds, and the log names any value
that differs from what they showed. A dimmer that leaves the network, or arrives
from another instance, is read again: it may have been reset to pair. Until its
first read a DIM1-Z shows its factory values (min 0 %, max and default-on
100 %, hold ramps 5 s, cold start off) and the extension's default fades, 0.8 s
on and 2 s off. Those two were never measured: the dimmers read so far hold
0.5 s each.

### DIM1-Z tap sequences and radio

- **15 taps on the top paddle** reboot it, keeping its settings, as its Reboot
  button does.
- **13-4-13**, then 4 taps on top, resets it and pairs it again, as on every
  model ([Pairing](Pairing)). **9-4-9** (9 top, 4 bottom, 9 top) also resets it to
  pair.
- **5-5-5** is the only reset Control4 documents for this generation (it
  "clears all your network connections"). It is untried here.
- **Antenna:** a DIM1-Z has a whip antenna coiled under its button. Pulling it
  out is worth trying on one that keeps dropping off, before moving routers.
- **Zigbee scenes don't work** on a DIM1-Z: it answers the Scenes cluster but
  stores and recalls nothing.

The [research map](DIM1%E2%80%90Z-capability-map) has the details.

### A DIM1-Z can be rebooted remotely

Its **Reboot** button (`/set`
`{"reboot": "reboot"}`) sends `0i c4.dm.rb`: its LEDs flash green, then white,
and it is back in about 2 s with its light at the same level and every setting
kept. It sends no reply, and Zigbee2MQTT may log the frame's delivery as failed:
it restarts on receipt. The extension also reboots a DIM1-Z on its own:
when it is listed under `devices_unreachable` ([Instance status](Instance-status)), and at its later missed
keepalives; and when it re-joins 3 times within 3.5 hours of its last reboot
(stuck re-joining), 30-60 s after the third announce. A dimmer gets at most 3
of these in any 24 hours, an hour or more apart (a count in memory, which a
Zigbee2MQTT restart starts again), and the instance at most one a minute.
None goes out while the instance reports `no_frames` or `sends_failing`, or
while more than 3 devices are unreachable at once: then every dimmer looks
unreachable, and the fault is not theirs. Each one is logged at warning. The
device option `auto_reboot: false` stops them for that dimmer; its Reboot
button still works. ADR 0006 records why
([docs/adr/0006-remote-reboot-of-stuck-dimmers.md](https://github.com/home-controls/control4-z2m/blob/main/docs/adr/0006-remote-reboot-of-stuck-dimmers.md)).

## KC120277, APD120 and SW120277 (one board)

The untested FPD120 runs
as an APD120. The untested KD120 takes the APD120's dimmer side (its `tv`
table and dimming phase read from it, fault, power and energy) and the
KC120277's keypad side (buttons, LEDs, backlight), with each position's button
behaviour read in place of the paddle halves'; health, multi-click times and TX
power as on both. Everything probed and tested on this board is in the
[KC120277 / APD120 / SW120277 capability map](KC120277-APD120-SW120277-capability-map).

- **Settings from the device.** About 30 s after a start, each one whose
  settings were never read has them read once: multi-click times, LED modes,
  radio TX power, firmware and bootloader versions, and on an APD120 its whole
  `tv` table in one `c4.dm.is` Get (min, max, default-on, fades, hold ramps,
  cold start) and its dimming phase; on an APD120 / SW120277 each paddle half's
  button behaviour; on a KC120277 its backlight. As on the DIM1-Z, the log
  names what differed, and a device that leaves or arrives from another
  instance is read again. Until then an APD120 shows its own factory values
  (min 10 %, hold ramps 5 s).
- **Health.** At each start and re-join it reads why it last restarted
  (`reset_reason`, EmberZNet's code in brackets: `software: reboot (SW RBT)`,
  `crash: assert (CRS AST)`, `power on (PWR)`, …), logged at warning on a crash
  or watchdog. An APD120 / SW120277 / KD120 also reports a `fault` (a short
  circuit or an overload on its load).
- **Power and energy.** `power` is the load's real watts, with `voltage`,
  `current`, `power_apparent` and `power_factor`, from each level report and a
  poll. `energy` (kWh) is the device's lifetime counter, about 1.27 Wh a count,
  for the Energy dashboard (Zigbee2MQTT creates the power factor entity
  disabled; enable it in Home Assistant if you want it). The counter falls back to its last flash save when
  the device reboots, so the extension keeps an offset and the total never
  falls. **Upgrading:** the old `device_temperature` entity (it was this
  counter, shown as °C) becomes unavailable: delete it, and its statistics, in
  Home Assistant.
- **Button behaviour.** Each paddle half has a `top_button_behaviour` /
  `bottom_button_behaviour`: `load_on`, `load_off`, `toggle`, `momentary` (dims
  while held, back on release) or `event_only` (only sends its taps). Factory:
  top `load_on`, bottom `load_off`. "Disabled" is left out on purpose: it makes
  every tap a double tap. On the SW120277, `paddle_local_control` stays as a
  /set key (on = the factory behaviours, off = both event-only). An APD120's
  light state comes only from its own level reports, so a toggling or
  event-only half shows right. A KC120277 has no load: all its buttons are
  event-only, and the extension leaves them so.
- **LEDs.** An APD120 / SW120277 has two LEDs: `led_top_…` (slot 01) and
  `led_bottom_…` (slot 04), each with an on colour, an off colour and a mode.
  Their colours saved under the old 12-slot keys move to these. Each LED mode
  (`led_top_mode`, `led_N_mode` on a KC120277) is `follow_load` (on colour while
  the load is on, off colour while off; what Control4 provisions on a paddle),
  `push_release` (the pressed colour while its button is held; a keypad's) or
  `programmed` (a colour from outside). `led_N_bound` stays as a key: on =
  `push_release`, off = `programmed`. A status colour (`led_status`) on a
  follow-load LED is one frame: the LED switches to programmed for it, and back
  to follow load when the status clears. Over a restart it keeps showing the
  status colour, as every LED keeps what it shows, until the next clear. An LED
  whose mode isn't read yet gets the colour without its mode changing. There is
  no pressed colour in programmed mode.
- **The KC120277's buttons.** The keypad can't report its kit of buttons (37
  layouts). The extension learns it from the buttons it sends from, so press
  each one once after pairing, or set the `button_layout` option to their
  positions from the top (`1, 3, 5` for three double-height buttons). Once known,
  only those buttons get actions and only their LEDs get entities, each named
  for the button it lights, a double-height button's second slot too.
  `button_numbering` gains `fitted`: the buttons `button_layout` lists are
  numbered 1, 2, 3 from the top, and a button it doesn't list after them (with a
  warning to add it). Without `button_layout`, `fitted` numbers as `slots`, so
  learning a new button never renumbers the others. `backlight_color` (off
  turns it off) and `backlight_brightness` set the light behind the engraving.
- **TX power.** `tx_power`, -8 to +2 dBm (Control4 provisions 0). A value set
  here is put back after a re-join if the device has lost it.

### A KC120277 or APD120 can be rebooted remotely too

With `0i c4.sy.rb`
(the [frame-type survey](Frame-type-survey) rebooted one of each). Unlike the DIM1-Z, it answers
before it restarts. It sends no device announce, so the extension reads its
reset reason again about 10 s after the reboot. An APD120's energy counter
falls to its last save; the energy total carries on from where it was. The
Reboot button, the automatic reboots, their limits and `auto_reboot` work as
for the DIM1-Z. The SW120277, the KD120 and the FPD120 are untested, so they get
neither.

## SR250 and SR260 remotes

What the SR260 does on the wire (commissioning, waking, the identity read,
menus, the text colour) is in [SR260 remote](SR260-remote). Setting one up to
drive a media player with the three SR260 blueprints, Apple TV command strings
included, is in control4-studio's
[SR260 media player guide](https://github.com/home-controls/control4-studio/blob/main/docs/guides/sr260-media-player.md).
Its keys and `/set` keys are in [MQTT API](MQTT-API).
