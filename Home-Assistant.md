The Control4 setup is two projects:

| | control4-z2m (this one) | [control4-studio](https://github.com/home-controls/control4-studio) |
|---|---|---|
| **Job** | Lets Zigbee2MQTT talk to Control4 devices | Decides what the devices do in Home Assistant |
| **Holds** | The Zigbee2MQTT extension and converter | The blueprints, the packages and the Studio add-on |
| **Installed into** | Zigbee2MQTT, by Control4 Studio or by hand | Home Assistant |

Install this first ([Install](Install): Control4 Studio's Zigbee2MQTT tab installs and updates it on every
instance, or copy the two files by hand). It gives each device a **Control4 events** entity in Home
Assistant, which the blueprints listen to ([MQTT API](MQTT-API#the-event-topic)). Then take the blueprints and packages
from control4-studio: its
[docs/blueprints.md](https://github.com/home-controls/control4-studio/blob/main/docs/blueprints.md) explains each one
and how to install it, with or without the Studio add-on.

Bug reports about what a blueprint or package does go to control4-studio; reports about what a device sends come to
[this repo's issues](https://github.com/home-controls/control4-z2m/issues).

**Upgrading from 0.4.1 or earlier?** The blueprints and packages used to be in
this repository. They are the same files in control4-studio. Automations you
already made keep working, and you don't need to move or rename anything in
Home Assistant.

## The contract

The blueprints rely on things this project promises: model names, the events
each device sends, the keys `/set` accepts. Those promises are written down in
one file, [`contract/home-assistant.json`](https://github.com/home-controls/control4-z2m/blob/main/contract/home-assistant.json),
so control4-studio can check its blueprints against them without importing this code.

- **What's in it:** every model and its aliases; each model's actions, the
  command each is published with, and its type on the Control4 events entity;
  the `/set` keys each family accepts; the status problem codes; real
  `control4/event` payloads; and recorded runs on the SR250 and SR260 (what the
  remote sent, what the extension published).
- **Where it comes from:** `test/ha-contract.test.ts` writes it from the
  source. Don't edit it by hand.
- **When it changes:** CI fails until you rewrite it with
  `npx vitest run -u test/ha-contract.test.ts`. A change to this file is a
  change to what Home Assistant sees, so say in the pull request what changed
  for the blueprints.
- **Changes that need both repositories** (a new model or event, and the
  blueprint that uses it): open a pull request in each. control4-studio's
  pins this branch's contract (`npm run sync-contract -- <branch>`). They can
  merge **in either order**: control4-studio's CI accepts a contract still in
  a pull request here, and its contract-follow workflow moves the pin to this
  repository's `main` or release by itself afterwards.
- **After a release:** if the contract is the same, control4-studio re-pins
  to the release tag by itself. If it changed, control4-studio's workflow
  opens a pull request there that syncs it, with CI checking the blueprints
  against it. A control4-studio release needs a release here first.
