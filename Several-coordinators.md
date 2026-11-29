A big Control4 install is easier on the devices split over several
coordinators: each network carries fewer route records, fewer broadcasts and
less polling, and the extension paces each one separately. Run one
Zigbee2MQTT instance per coordinator, each with the two files installed
(Control4 Studio installs and updates them all from one page: [Install](Install)).

## Per instance

- Its own `mqtt.base_topic` (`zigbee2mqtt`, `zigbee2mqtt_2`, …), its own data
  directory, and `serial.adapter: ember`.
- Its own Zigbee channel, PAN ID and extended PAN ID (Zigbee2MQTT generates
  the last two). Keep the channels apart (for example 15, 20 and 25) and clear
  of your Wi-Fi.
- Permit join on **one** instance at a time: a Control4 device joins whichever
  network is open.

**Home Assistant** needs nothing per instance: the blueprints and packages
use the shared `control4/…` namespace ([MQTT API](MQTT-API#the-shared-namespace)), and the HA devices come from each
instance's discovery as usual.

## Ember stack settings

By default the coordinator broadcasts a
many-to-one route request after every single delivery failure (at most every
5 s). On a mesh of older Control4 routers those broadcasts are the traffic
that hurts most. A `stack_config.json` next to `configuration.yaml` changes
it (missing keys keep their defaults; the start-up log shows
`Using stack config {…}`):

```json
{
  "CONCENTRATOR_MIN_TIME": 10,
  "CONCENTRATOR_MAX_TIME": 90,
  "CONCENTRATOR_DELIVERY_FAILURE_THRESHOLD": 3,
  "CONCENTRATOR_ROUTE_ERROR_THRESHOLD": 3
}
```

Restart Zigbee2MQTT after changing it. Start with these and watch failed sends
and route refreshes (on each instance's Bridge device, or per device with
`stats`) before going further.

## Polling

The APD120 / FPD120, SW120277 and KD120 read ambient light and
power every 30 s, and the KC120277 reads ambient light every 30 s. Per device, the options
`ambient_light_poll` and `power_poll` (seconds, minimum 10, `0` = never; `power_poll` reads power and energy)
stretch or stop that; changes apply without a restart.

## Tap window

A tap sequence stays open 0.55 s after each tap for another
one before its `fast_*` count is published. On every model with buttons except
the remotes and the Z2IO, the device option `tap_window` (seconds, 0.25-1.5;
outside that it is clamped, and a value that isn't a number means 0.55)
widens it for a room of slow tappers or narrows it for a faster single tap.
A change applies from the next tap sequence, without a restart. Under the
c4_device blueprint's Auto response, a single tap toward OFF on a button with
multi-tap actions waits out this window; a tap toward ON runs at once (early
commit,
[docs/adr/0002-early-commit-only-toward-on.md](https://github.com/home-controls/control4-z2m/blob/main/docs/adr/0002-early-commit-only-toward-on.md)).

How the extension keeps devices reachable, and what it logs when one isn't, is in
[Availability and recovery](Availability-and-recovery).

## Moving a device

To move a device to another coordinator: pair it on the new instance,
removing it from the old one first if you can. Nothing to stop and nothing to
run. When it joins, the new instance asks the others over `control4/handoff/…`,
and the one that had the device last hands over:

- its saved settings (learned model, LED colours, fades, paddle options, Z2IO
  mode, remote rows, …), which replace whatever the new instance held for it;
  a value set on the new instance since the join wins;
- its friendly name (kept as the IEEE if that name is taken on the new instance,
  with a log line saying so);
- its whole Zigbee2MQTT device options block: `homeassistant` overrides,
  `filtered_attributes`, `tap_window` and the extension's other options.

The learned model applies at once, so the device skips the C4-Zigbee wait. A
moved device keeps its LED colours and gets no LED defaults. The old instance
then drops its saved settings. If you re-paired the device without removing
it, the old instance also force-removes its record, so it stops answering
`control4/<ieee>/set` and stops republishing discovery over the new instance's.
Values are stored only: nothing is written back into the device.

What doesn't follow: the device's Home Assistant entities are new, since
Zigbee2MQTT's `unique_id` carries the base topic. They come back under
Zigbee2MQTT's default entity ids through the carried name, so an entity id
you changed in Home Assistant has to be changed again.

Only an instance that has had the device in its own Zigbee2MQTT answers. A copy
left by the ZHA import or `--copy` never does. When the old instance is down, no
one answers within a few seconds and the device starts as new. That is the one
case left for `move-c4-settings`, with both instances stopped:

```
node tools/move-c4-settings.mjs <old-data-dir> <new-data-dir> 0x000fff0000123456 --dry-run
node tools/move-c4-settings.mjs <old-data-dir> <new-data-dir> 0x000fff0000123456
```

The import from ZHA ([Moving from ZHA](Moving-from-ZHA)) can be run into each instance; each one only uses
the entries of the devices it has.
