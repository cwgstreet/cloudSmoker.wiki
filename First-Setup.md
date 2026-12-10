# First Setup

This page connects the device to WiFi, ThingSpeak and ntfy. Do these steps before your first cook. Bluetooth is optional and covered at the end.

## Before you start

You need:

* A WiFi network on 2.4 GHz. The ESP32-C3 doesn't support 5 GHz.
* A free MathWorks account for ThingSpeak.
* The ntfy app on your phone.

## 1. Set up ThingSpeak

Go to [ThingSpeak](https://thingspeak.mathworks.com/), create a free account if you don't have one, and log in.

Create a **cloudSmoker2** channel in your MathWorks account and add eight fields, in the order below. The order matters. A channel with the fields out of order accepts uploads without error and shows the wrong values on the dashboard.

| Field | Name | Units |
|:--- |:--- |:--- |
| 1 | MEAT1 | °F |
| 2 | MEAT1 target | °F |
| 3 | MEAT2 | °F |
| 4 | MEAT3 | °F |
| 5 | PIT | °F |
| 6 | PIT min | °F (blank when min is Off) |
| 7 | PIT max | °F |
| 8 | Power bank | % (blank when no base is known) |

The [ThingSpeak Dashboard](ThingSpeak-Dashboard) page covers how to build the dashboard charts and tiles from these fields.

Find the channel's write API key in its API Keys settings and copy it. You'll enter it in Step 3. Note the channel ID as well. You'll need it for some dashboard visualisations and for the device setup.

Keep the write key secret. Anyone who has it can write data to your channel. Each device needs its own channel, so don't reuse one channel for two devices.

![New Channel](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/ThingSpeak_New_Channel_Dashboard.png)

![Channel keys](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/ThingSpeak_API_Keys_Dashboard.png)

![Channel Sharing](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/ThinkSpeak_channel_sharing.png)



## 2. Set up notifications with ntfy

Install the ntfy app and subscribe to a topic. The topic name is the only thing that keeps your alerts separate from anyone else's, so use a recognisable prefix followed by a long random string. For example, `cloudSmoker2_` followed by random characters. A name like `cooking-kitchen` is easy to guess. Don't post your topic name publicly.

You don't need an ntfy account to use the ntfy mobile app. If you do set up an online ntfy account, the [ntfy web app](https://ntfy.sh/app) has a random name generator under Subscribe to topic, which is an easy way to get a unique topic. The same page lets you send a test notification to your topic under Publish notification. Use it to check the notification reaches your phone before you connect the device.

## 3. Connect device to WiFi

With no saved network, the device starts a WiFi setup access point when it powers up. Join the `cloudSmoker_set-Up_AP` network from your phone or laptop.

Once you're connected to that network:

1. Enter your home network's SSID and password.
2. Enter the ThingSpeak channel ID and write API key from Step 1.
3. Enter your ntfy topic from Step 2.
4. Select Save.

If the portal times out before you finish, the device keeps running offline. Restart the device to open the portal again.

If the device has joined your home network but you haven't finished entering the ThingSpeak and ntfy details, it stays on the network without them. In that case, go to `Settings` > `Connectivity` to open the setup portal again and complete the fields.

Readings and alerts still work on the device while it's offline. Nothing reaches ThingSpeak or your phone until it's connected to WiFi and has both the ThingSpeak and ntfy details.

![Connectivity Screens](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/wifi_connectivity_triple.jpg)


## 4. Test

### Check ThingSpeak upload

Start a bench test with a probe plugged in. The device uploads a reading to ThingSpeak about once a minute, so within a few minutes the channel should show new entries. Compare the values with the device display. They should match.

A blank field is normal. An unplugged probe leaves its field empty, and so does PIT min when its alert is Off.

### Check ntfy notifications

Send a test notification and confirm it arrives on your phone before you rely on it. The simplest trigger is to power cycle the device or unplug a probe. Check which of these sends an alert on your setup.

![ntfy example](https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/ntfy_message_example_pair.jpg)



## 5. Bluetooth (optional)

BLE Serial lets a paired phone send the same commands as the USB serial connection, and receive serial terminal output. It's an advanced feature, mainly for field debugging and diagnostics. BLE is off by default. Turn it on in `Settings` > `BLE Serial`.

To pair over Bluetooth, your phone asks for a six-digit passkey. The passkey is shown on the device display under `Settings` > `BLE Serial`. Enter it, and the phone stays paired across restarts.

## If something doesn't work

See [Troubleshooting](Troubleshooting). If you haven't already, read [Calibrating Probes](Calibrating-Probes) next.

<!-- IMAGE: ThingSpeak channel field list, fields named as in the table -->
<!-- IMAGE: ThingSpeak API Keys page with the write key highlighted -->
<!-- IMAGE: ntfy topic subscription screen on the phone -->
<!-- IMAGE: Phone notification of a test alert -->
<!-- IMAGE: Live ThingSpeak dashboard with values populated -->