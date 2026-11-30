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

3. **Create a ThingSpeak channel.** Create a free account and a private channel with eight fields, in the order given on [ThingSpeak Dashboard](ThingSpeak-Dashboard). The field order matters: a channel with the fields out of order uploads without error and shows the wrong values. Copy the channel's write API key.

4. **Connect to WiFi and ThingSpeak.** Follow [First Setup](First-Setup) to join your WiFi network and enter the write key on the device's Connectivity page. Check that the device reports a successful upload.

5. **Set up notifications.** Install the ntfy app on your phone, choose a topic name that is hard to guess, and enter the same topic on the device. Follow [First Setup](First-Setup) for the steps. Confirm a test notification arrives before you rely on it.

6. **Calibrate the probes.** This is optional, but it improves accuracy. Follow [Calibrating Probes](Calibrating-Probes) before your first real cook.

7. **Tell the device about the power bank.** Go to Settings > Power Bank and enter the capacity and the current charge.

8. **Start a cook.** Set the pit minimum and maximum and a target for each meat probe. The defaults are 225 to 250 °F for the pit and 203 °F for meat. Rotate the encoder to move between screens. Hold to confirm a change.

9. **End the cook.** Hold on the cook screen and confirm End cook. The device returns to the launch pad.

If something looks wrong, see [Troubleshooting](Troubleshooting).