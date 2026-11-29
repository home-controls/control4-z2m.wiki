Permit join in Zigbee2MQTT, then pair the device with its buttons. The tap
sequences are the same on every Control4 Zigbee wall device ("top" is the top
paddle or top-most button, "bottom" the bottom-most):

1. **13-4-13** (13 taps on top, 4 on the bottom, 13 on top) resets the device
   and takes it off the network it was on.
2. **4 taps on top** then put it in pairing mode, and it joins the network that
   is open.

With several coordinators, permit join on **one** instance at a time: a Control4 device joins whichever network is
open ([Several coordinators](Several-coordinators)).

A Control4 device never answers the standard Zigbee interview, so it
first shows up as **C4-Zigbee** (generic); its next check-in (seconds to a few
minutes) carries the real model and the device is re-resolved to its full
definition automatically. To skip the wait, set it by hand:
`<base>/<device>/set` (or `control4/<ieee>/set`) `{"c4_model": "C4-DIM1-Z"}` (or the bridge request
`set_model`, in [MQTT API](MQTT-API#bridge-requests)).

**A model not in the [Supported devices](Supported-devices) table** stays **C4-Zigbee**, and its **Reported model**
entity names what it checked in as. It is still kept on the network (its check-ins
are answered), `c4_get` / `c4_send` still reach it, the frames it sends are logged
at info (`Control4 UNSUPPORTED …`; the first 500 after each start, the rest at
debug), and about 30 s after it appears a one-time,
read-only fingerprint read logs which protocol it speaks. Those log lines are what
adding the model takes ([Unsupported models](Unsupported-models), and Part B of
[Testing a device](Testing-a-device)). Once a build supports it, the device is adopted with no re-pairing.

A DIM1-Z has more tap sequences (a reboot, other resets): see
[DIM1-Z tap sequences and radio](Supported-devices#dim1-z-tap-sequences-and-radio).
