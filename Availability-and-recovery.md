How the extension tells whether a Control4 device is reachable, what it logs when one stops answering, and how
it gets one back. An unreachable device shows in each instance's status as `devices_unreachable`
([Instance status](Instance-status)).

## Availability

With Zigbee2MQTT availability on, the extension answers its
pings honestly: the models known to answer a Control4 Get (DIM1-Z, APD120,
SW120277, KC120277), and any other device that has answered one since
Zigbee2MQTT started, must answer one; the other mains devices (keypads, KD120,
FPD120, fan, outlets, ROSW120, FS1-Z, Z2IO, until they have answered a Get)
count as online when the Get is delivered (acknowledged by their radio) and
offline when it is not; either success refreshes `last_seen`. The battery remotes are not pinged. A frame a mains device sends
directly to the coordinator counts as "seen" (and refreshes `last_seen`), so
quiet devices are only pinged when they really went silent. Its broadcasts,
such as the hourly check-in, don't: a device that still has power but can't be
reached keeps checking in, and would otherwise show online for ten minutes
after each one. A remote counts as seen on any frame.

## Evidence in the log

Zigbee2MQTT logs announces and address changes at
debug level only. For Control4 devices the extension logs them at info, along
with two more things worth knowing when one stops answering (archived issue 60):

- `<name> announced itself at network address N`: it re-joined or powered up.
- `<name> (<ieee>) changed network address A -> B`: it re-joined under a new
  address.
- `a Control4 frame came from network address N, which Zigbee2MQTT does not
  know`, logged once per address.
- `<name>'s controller identity (...) was not delivered`: a Control4 device
  whose check-in goes unanswered treats its controller as lost.

The addresses are decimal, as in herdsman's `Received network/route error ...
for "N"` lines, so a burst of route errors can be matched to the device that
held that address at the time.

## Re-joins

A Control4 device whose check-in goes unanswered counts its
controller as lost and re-joins the network, often under a new address. On
2026-11-04 two DIM1-Zs did this, and their firmware stayed deaf until rebooted
(archived issue 60). So the extension never leaves a check-in unanswered, and watches
every re-join:

- **An undelivered check-in reply is retried.** The extension refreshes routes
  and asks the device for its network address (its direct reply gives the
  coordinator a fresh route), then sends the identity again after 3 s and after
  another 10 s.
- **A check-in from an address Zigbee2MQTT doesn't know yet is answered at
  once,** by that address, while Zigbee2MQTT looks the address up.
- **A device that announces itself gets the identity** three times, 4 s apart,
  starting 2–7 s in.
- **A router that answers Gets and re-joined must answer again** (a DIM1-Z,
  APD120, SW120277, KC120277, or another that has answered a Get). It
  gets a Get 2 minutes after its announce and another at 4 minutes. If it
  answers neither, it's listed under `devices_unreachable` straight away, with
  the reboot advice, instead of after about 40 minutes of missed keepalives.
  Its next direct frame clears it. A DIM1-Z, KC120277 or APD120 is rebooted
  remotely then.
- **A DIM1-Z, KC120277 or APD120 that keeps re-joining is rebooted.** At its
  third announce within 3.5 hours, it gets its reboot frame 30-60 s later (after its identity sends),
  within the limits in [A DIM1-Z can be rebooted remotely](Supported-devices#a-dim1-z-can-be-rebooted-remotely).
  The count starts again after any reboot, its
  Reboot button's included. `auto_reboot: false` stops it.
