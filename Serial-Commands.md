# cloudSmoker2 Serial Commands

The device accepts typed commands over USB serial and over BLE Serial. This can be helpful for a power user or when debugging. Both use the same command handler, so a command does the same thing whichever link it arrives on. Commands are case-sensitive, except probe names, which can be typed in any case.

:warning: **Power Users Only.** Some commands change stored calibration or the power bank estimate, and can affect measurement accuracy. Each one asks for confirmation before it applies.

The commands in the first table below are in every build. The commands in the debug table are only in builds that define their flag. See [Debug Builds](https://github.com/cwgstreet/cloudSmoker/wiki/Firmware-Overview) for the debug environment.

---

## Connecting

**USB:** open any serial terminal at 115200 baud. Use a terminal that doesn't reset the board when it opens the port.

**BLE:** allows Bluetooth serial terminal communication with the device. I recommend the free app **BLE Serial**. First, pair the phone using the six-digit pair code shown on the BLE settings screen. Commands are only accepted over an encrypted, bonded link, so a phone that hasn't paired can't send them. BLE can be turned on or off in Settings (**off** by default to conserve power).

---

## Commands in All Builds

| Command | What it does |
|---|---|
| `help` | List the commands in this build |
| `passkey` | Show the BLE pair code |
| `calShow` | Show the 5 V rail reading and the correction for each probe |
| `cal <probe> <gain> <offset>` | Set one probe's correction. Gain 0.9 to 1.1, offset -9 to +9 °F. Needs confirmation |
| `calReset` | Return all probes to gain 1.0 and offset 0.0. Needs confirmation |
| `calReset <probe>` | Return one probe to gain 1.0 and offset 0.0. Needs confirmation |
| `railV <volts>` | Set the measured 5 V rail, range 4.5 to 5.5 V. Needs confirmation |
| `charge` | Show the charge drawn from the power bank since the count last started |
| `chargeReset` | Restart the charge count at 0. Needs confirmation |
| `cookShow` | Show whether a cook is stored |
| `cookInfo` | Show the stored cook, the charge and the age of the last checkpoint |
| `yes` | Apply the held command |
| `no` or `cancel` | Drop the held command |

Probe names are `PIT`, `MEAT1`, `MEAT2` and `MEAT3`.

---

## Confirming a Change

The commands marked "Needs confirmation" don't apply straight away. The first command prints a warning that says what the change affects:

```
> cal MEAT1 1.0 0
Warning!  Replace this probe's calibration? Changes every reading from it.
Expert use only. Type yes to apply, or no to cancel.
> yes
```

The warning text depends on the command. `calReset` says the readings stay but lose their correction. `chargeReset` says the battery estimate restarts.

- Typing `yes` applies the held command, and the command then prints its normal reply.
- Typing `no` or `cancel` drops it.
- Any other command also drops it.
- If 30 seconds pass with no `yes`, the change is dropped and the device prints `confirmation timed out: nothing changed`. This happens on its own, without another command.

Only one command can be held at a time. The USB and BLE links share the same held command, so a `yes` from a phone can confirm a change started over USB, and the reverse is also true.

---

## Debug Build Only

| Command | What it does | Flag |
|---|---|---|
| `cookEnd` | Clear the stored cook flag. Charge count and targets are unchanged | `DEBUG_COOK_CMDS` |
| `cookAge <hours>` | Move the stored last checkpoint back, to test the stale-cook path | `DEBUG_COOK_CMDS` |
| `updatetest` | Dry run of a signed update: fetch, verify and hash, without staging | `DEBUG_COOK_CMDS` |
| `updatecommit` | Gate test: a version 100 release, with commit set, must be refused as not newer. See [OTA Firmware Updates](https://github.com/cwgstreet/cloudSmoker/wiki/V2-OTA) | `DEBUG_COOK_CMDS` |
| `updateinstall` | Stage the signed update for the next boot. Reset the board afterwards | `DEBUG_COOK_CMDS` |
| `otapw` | Print the stored OTA password over USB only. Used with the OTA upload | `DEBUG_OTA` |

`otapw` replies over USB only. Its reply never goes to the BLE link, although a connected phone can still send the command. Keep it out of production builds.
