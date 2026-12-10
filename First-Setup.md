# First Setup

This page connects the device to WiFi, ThingSpeak and ntfy. Do these steps before your first cook. Bluetooth is optional and covered at the end.

## Before you start

You need:

* A WiFi network on 2.4 GHz. The ESP32-C3 doesn't support 5 GHz.
* A free MathWorks account for ThingSpeak.
* The ntfy app on your phone.


## 1. Set up ThingSpeak

Go to [ThingSpeak](https://thingspeak.mathworks.com/), create a free account (if required) and log in.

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

Find the channel's write API key in its API Keys settings and copy it.  You will need this in Step 3 connecting Device to Wifi.  Keep the key secret. Anyone who has it can write data to your channel.

Also make note of the channel ID which will be required for some of the dashboard visualisations.

Each device needs its own channel. Don't reuse one channel for two devices.

## 2. Set up notifications with ntfy

Install the ntfy app and subscribe to a topic. The topic name is the only thing that separates your alerts from anyone else's, so choose a recognisable name followed by long, random character string. A name like `cooking-kitchen` can be guessed but something like `cloudSmoker2_pj9czpbzyWjoLAKU` is quite unique. Don't post your topic name publicly.

If you choose to create an online ntfy account (account is not necessary to use the app - you only need to know the unique topic name), the [ntfy app website](https://ntfy.sh/app) provides a random name generator under `Subscribe to topic` which is an easy way to generate a unique cloudSmoker2 name.  The site also provides a way to send a test notification to your topic under `Publish notification`.  Use this to send a test notification to your mobile device from the ntfy web page.


## 3. Connect device to WiFi 

With no saved network, the device starts a wifi setup access portal when it powers up.  Join the `cloudSmoker_set-Up_AP` network the portal advertises to your phone or laptop. 

Once connected to this network: 

   1) Enter your home network SSID and then enter its password.
enter the key. 
   2) Enter the ThingSpeak Channel number and Write API key from Step 1 
   3)Enter your ntfy topic from Step 2 in the appropriate field \
   4) Hit save 

If the portal times out before you finish, the device keeps running offline. Restart the device to open the portal again. If you have entered the network SSID and password successfully but have not finished entering the remaining information, the device will connect to the designated network.  In this case, you will need to go to `Settings` > `Connectivity` will will force the device into Access Point mode again where you can complete the field entry.

Readings and alerts still work on the device while it's offline, but nothing reaches ThingSpeak or ntfy on your phone until it connects to the wifi network and has access to the keys.

## 4. Test

### Check ThingSpeak upload
Start a benchtop cook with a probe plugged into the device.  The device uploads a reading to ThingSpeak about once a minute. Within a few minutes of connecting, the channel should show new entries. Compare the values with the device display. They should match.

A blank field is normal. An unplugged probe leaves its field empty, and so does PIT min when its alert is Off.

### Check ntfy push notifications
Then send a test notification from the device and confirm it arrives on your phone before you rely on it.  The easiest way to trigger a notification is to either power cycle the device or unplug a probe.



## 5. Bluetooth (optional)

The **BLE Serial** app lets a paired phone send the same commands as the USB serial connection and receive serial terminal data. It's an Advanced User feature mainly for field debugging and diagnostics. BLE is off by default to conserve power, and you can turn it on in `Settings` > `BLE Serial`.

To pair over Blutetooth, your phone asks for a six-digit passkey. The six digit passkey is shown on the device display when in `Settings` > `BLE Serial`.  Enter it, and the phone stays paired across restarts.

## If something doesn't work

See [Troubleshooting](Troubleshooting). Next, read [Calibrating Probes](Calibrating-Probes) if you haven't already.



'''
images to add
Setup portal screen capture from a phone, showing the network list. Readers will look for this first.
Connectivity page on the device, with the write key and ntfy topic fields visible (blur the key). Show the actual screen, since readers will be matching labels.
ThingSpeak channel setup: a screenshot of the field list, with the fields named as in the table above.
ThingSpeak API Keys page with the write key location highlighted.
ntfy topic subscription screen on the phone.
Phone notification of a test alert. This confirms the end-to-end path works.
Live ThingSpeak dashboard with values populated, to show what a working setup looks like. Link to ThingSpeak Dashboard for the build steps.
'''