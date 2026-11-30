# Quick Start

This gets a cloudSmoker2 reading temperatures and sending alerts. Each step links to the page with the detail.

## What you need

* A cloudSmoker2 unit
* A USB-C power bank. The device assumes 10,000 mAh unless you tell it otherwise.
* Probes that match the spec on [Safety and Probes](Safety-and-Probes). Some units ship without probes.
* A WiFi network, a phone with the ntfy app, and a free ThingSpeak account

## Steps

1. **Plug in the probes.** Push each probe fully into its jack: pit, meat 1, meat 2 and meat 3. An empty jack reads NO DATA, which is expected.

2. **Connect the power bank.** Plug it into the USB-C port. The device starts and shows the splash screen. With no saved WiFi network, it runs offline until you set one up.

3. **Set up connectivity.** Follow [First Setup](First-Setup) to join WiFi, set your ntfy topic, and enter your ThingSpeak write key.

4. **Calibrate the probes.** This is optional, but it improves accuracy. Follow [Calibrating Probes](Calibrating-Probes) before your first real cook.

5. **Tell the device about the power bank.** Go to Settings > Power Bank and enter the capacity and the current charge.

6. **Start a cook.** Set the pit minimum and maximum and a target for each meat probe. The defaults are 225 to 250 °F for the pit and 203 °F for meat. Rotate the encoder to move between screens. Hold to confirm a change.

7. **Check that alerts arrive.** Before you rely on them, confirm a notification reaches your phone.

8. **End the cook.** Hold on the cook screen and confirm End cook. The device returns to the launch pad.

If something looks wrong, see [Troubleshooting](Troubleshooting).