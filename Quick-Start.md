# Quick Start

This gets a cloudSmoker2 reading temperatures, providing data to the cloud dashboard and sending alerts. Each step links to the page with the detail.

## What you need

* A cloudSmoker2 unit
* A USB-C power bank. The device assumes 10,000 mAh unless you tell it otherwise.
* Probes that match the spec on [Safety and Probes](Safety-and-Probes). Some units ship without probes.  If required, 3D print or fit the provided zip-tie probe labels to uniquely identify each probe.
* A WiFi network, a phone with the free ntfy app, and a free ThingSpeak account

## Steps

1. **Plug in the probes.** Push each labelled probe fully into its corresponding jack (enclosure label): Pit (P), Meat1 (M1), Meat2 (M2) and Meat3 (M3). The minimum setup is Pit and one meat probe, generally Meat1.  An empty jack reads NO DATA, which is expected.

2. **Connect the power bank.** Plug it into the USB-C port. The device starts and shows the splash screen. With no saved WiFi network, it runs offline until you set one up.

3. **Create a ThingSpeak channel.** Create a free account and a private channel with eight fields, in the order given on [ThingSpeak Dashboard](ThingSpeak-Dashboard). The field order matters: a channel with the fields out of order uploads without error and shows the wrong values. Copy the channel's write API key.

4. **Set up notifications.** Install the **ntfy** app on your phone, choose a topic name that is hard to guess, and enter the same topic name on the device. Follow [First Setup](First-Setup) for the steps. Confirm a test notification arrives before you rely on it.

5. **Connect to WiFi and 3rd Party services.** Follow [First Setup](First-Setup) to join your WiFi network, enter the ThingSpeak write key on the device's Connectivity page and to subscribe to your ntfy topic. Check that the device reports a successful upload.

6. **Calibrate the probes.** This is optional, but it improves accuracy. Follow [Calibrating Probes](Calibrating-Probes) before your first real cook.

7. **Tell the device about the power bank.** Go to Settings > Power Bank and enter the capacity and the current charge.

8. **Start a cook.** Set the pit minimum and maximum and a target for each meat probe. The defaults are 225 to 250 °F for the pit and 203 °F for meat. Rotate the encoder to move between screens. Press to confirm a change.

9. **End the cook.** press hold on the cook screen to open Cook Options, then select `End cook`. This clears the stored cook and returns the device to the splash screen.


If something looks wrong, see [Troubleshooting](Troubleshooting).