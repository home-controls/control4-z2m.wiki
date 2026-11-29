control4-z2m is a port of control4-zha-quirks, a ZHA quirks package for the same devices: same devices, same
buttons and gestures, same LED engine, same remote LCD menus, same settings.

1. Note what you want to keep, then stop using the devices in ZHA.
2. Pair them to Zigbee2MQTT ([Pairing](Pairing); a different coordinator / network means
   re-joining each device).
3. Bring the quirks' settings over — learned models, LED colours, fades,
   paddle options, Z2IO mode, SR250 room — with Zigbee2MQTT stopped:

   ```
   node tools/import-zha.mjs <ha-config>/.storage <zigbee2mqtt-data> --dry-run
   node tools/import-zha.mjs <ha-config>/.storage <zigbee2mqtt-data>
   ```

   Values already set on the Zigbee2MQTT side win; a backup of the old
   `control4.json` is kept. With [several coordinators](Several-coordinators), run it into each instance; each
   one only uses the entries of the devices it has.
4. Swap ZHA blueprints / scripts for control4-studio's ([Home Assistant](Home-Assistant)). The entities change
   names (`light.<friendly_name>`, …); automations that use device triggers
   need re-picking.

## Differences from the ZHA quirks

- No periodic many-to-one route request pump: the Ember stack's concentrator
  already sends them; the extension only adds a rate-limited one (60 s) when a
  send to a Control4 device fails.
- The FS1-Z capture mode is not ported.
- A few latent bugs in the ZHA blueprints are fixed in the ports in
  control4-studio (optional target inputs default to `{}`; the room display's
  room helper defaults to `[]`), and its `control4_keypad_identify` package also
  creates the identify-mode notification automation its ZHA original only
  described.
- The sensor's `button` is the button name (`button_3`) rather than ZHA's
  endpoint arithmetic; `button_id` carries the raw id.
- The `set_led_*`, `set_*ramp*`, `send_raw` and `send_get` `/set` keys are the quirks' LED-cluster and ramp-cluster
  commands under the same names and fields ([MQTT API](MQTT-API#set-keys)).
- Beyond the quirks:
  - every Control4 device's availability comes from its answering;
  - unreachable devices are listed in the instance status, with an HA notice;
  - a DIM1-Z's settings are read from it;
  - a DIM1-Z, KC120277 or APD120 has a Reboot button and is rebooted when stuck;
  - `c4_send` can send interrupt (`0i`) frames.
