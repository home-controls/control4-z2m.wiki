control4-z2m runs Control4 Zigbee devices on **stock Zigbee2MQTT**: two files dropped into the Zigbee2MQTT data
directory, an external extension and an external converter, with no fork and no custom image, so it works with the
Home Assistant add-on. The [README](https://github.com/home-controls/control4-z2m#readme) says what it is in short;
this wiki has the rest.

## Using it

| Page | What it covers |
|---|---|
| [Install](Install) | Zigbee2MQTT's settings, installing and updating with Control4 Studio or by hand, a build that isn't a release |
| [Pairing](Pairing) | The tap sequences, the C4-Zigbee wait, a model this build doesn't know |
| [Supported devices](Supported-devices) | Every model, what it exposes and which are untested; the DIM1-Z and the KC120277 / APD120 / SW120277 in detail |
| [Home Assistant](Home-Assistant) | How this repo and control4-studio fit together, and the contract between them |
| [Several coordinators](Several-coordinators) | One Zigbee2MQTT per coordinator, Ember stack settings, polling, the tap window, moving a device |
| [Moving from ZHA](Moving-from-ZHA) | Bringing the ZHA quirks' settings over, and how the two differ |

## Reference

| Page | What it covers |
|---|---|
| [MQTT API](MQTT-API) | Actions, the event topic, the shared `control4/…` namespace, `/set` keys, bridge requests |
| [Instance status](Instance-status) | `control4/status/<base>`, its problem codes, and the Home Assistant notices |
| [Availability and recovery](Availability-and-recovery) | How a device counts as online, what the log shows, and how re-joins are handled |

## Testing a device

[Testing a device](Testing-a-device): what to try on each model, what to record, and how to report it. A model only
becomes supported once someone has done this on a real unit.

## Research

What each device does on the wire, probed and tested:

| Page | What it covers |
|---|---|
| [DIM1-Z capability map](DIM1%E2%80%90Z-capability-map) | Every readable name, the `tv` table, setting the level, hardware fades (`0i c4.dm.rtl`), the remote reboot (`0i c4.dm.rb`), and Control4's docs and other people's work for this generation |
| [KC120277 / APD120 / SW120277 capability map](KC120277-APD120-SW120277-capability-map) | The same for one board in three fit-outs: button wires, LED slots and modes, button behaviours, backlight, ambient light, power telemetry, reset reason, and the write tests |
| [SR260 remote](SR260-remote) | Commissioning, waking, the identity read, menus, the text colour |
| [Unsupported models](Unsupported-models) | Models people have that aren't supported yet: what each is, what is known of how it talks, and what adding it takes |

## Plans

| Page | What it covers |
|---|---|
| [Device completion plan](Device-completion-plan) | What is left to make every model complete, phase by phase |
| [Frame-type survey](Frame-type-survey) | Finding the commands the devices take that no Get shows |
| [SR260 exploration](SR260-exploration) | What else the remote can do: beep, backlight, awake time, what its screen can draw |
| [HA updates plan](HA-updates-plan) | Installing and updating from inside Home Assistant; Control4 Studio's Zigbee2MQTT tab now does it for the extension and converter |

What is left is also in the repo's issues: [#6](https://github.com/home-controls/control4-z2m/issues/6) maps what
each model still needs to be complete,
[#7](https://github.com/home-controls/control4-z2m/issues/7)-[#16](https://github.com/home-controls/control4-z2m/issues/16)
are the research and verification items (some need a person at a device, or a model no unit has been available to
test, such as an SW120277 or an auxiliary keypad), and
[#18](https://github.com/home-controls/control4-z2m/issues/18) is the herdsman drift canary. Older docs and commit
messages use issue numbers up to #118 from an archived tracker; those are not this repo's issues, and this wiki calls
them "archived issue N".

## In the repository

These stay with the code, so they change in the same pull request as it:

| File | What it holds |
|---|---|
| [CONTRIBUTING.md](https://github.com/home-controls/control4-z2m/blob/main/CONTRIBUTING.md) | How to make a change, the tools, releases, and the privacy rule |
| [GLOSSARY.md](https://github.com/home-controls/control4-z2m/blob/main/GLOSSARY.md) | The words used here: button wire, button behaviour, LED slot, LED mode, unreachable, remote reboot, … |
| [docs/adr/](https://github.com/home-controls/control4-z2m/tree/main/docs/adr) | Decisions that would surprise a reader, such as ADR 0006, the automatic remote reboot |
| [docs/CODE_STYLE.md](https://github.com/home-controls/control4-z2m/blob/main/docs/CODE_STYLE.md) | Formatting, lint, names, CI |
| [SECURITY.md](https://github.com/home-controls/control4-z2m/blob/main/SECURITY.md) | Reporting a vulnerability |

## Questions and reports

Questions, setups to share and ideas go in [Discussions](https://github.com/home-controls/control4-z2m/discussions);
bugs, device reports and planned work in [issues](https://github.com/home-controls/control4-z2m/issues).

## Editing this wiki

Only people with push access to the repo can edit it, and everything in it is public, history included. Never write
people's or rooms' names, house names, home hosts, IP addresses or email addresses into a page: use the device's model
and a neutral name ("a DIM1-Z", "the kitchen keypad"). The repo's privacy check runs on the wiki after every edit;
[CONTRIBUTING.md](https://github.com/home-controls/control4-z2m/blob/main/CONTRIBUTING.md#the-wiki) says how to run it
before you push.
