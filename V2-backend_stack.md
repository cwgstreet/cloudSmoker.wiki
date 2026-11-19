### ntfy (push notifications)

[ntfy](https://ntfy.sh) is an open-source publish and subscribe service. The device sends a short message to a named topic, and the ntfy app on your phone, or a browser tab, receives it as a push notification. The public server at ntfy.sh is free and requires no account. You can run your own server, but this is optional.

The device only publishes to a topic, so the one setting you choose is the topic name.


#### Creating Your Unique ntfy Topic

To prevent your notifications from colliding with another user's, give your topic a recognizable prefix followed by a random six-digit code (for example, `cloudSmoker2_482910`).

1. Open the [ntfy web app](https://ntfy.sh).  Sign up or log in, then click **Subscribe to topic**.
2. Click the **Generate name** button to create a random 16 character string.
3. Click inside the topic text box, replace the generated text with `cloudSmoker2_` followed by at least eight random numbers (or keep the generated suffix after your prefix), and click **Subscribe**.

> [!NOTE]
> 
> **Privacy & Security:** Topics on public ntfy servers are not password-protected—anyone who knows or guesses your topic name can read or send messages to it. Adding eight random digits prevents accidental overlaps, but if you are sending sensitive alerts, use a longer random suffix (e.g., 12+ characters).
>

## Notification Alerts with ntfy.sh

cloudSmoker2 sends a phone notification when a meat probe reaches its done temperature. Notifications go through [ntfy.sh](https://ntfy.sh), a free, open-source push service. No account is needed.

## How it works

Each meat probe (MEAT1, MEAT2, MEAT3) has two flags for each cook:

- **doneFlag**: set the first time that probe reaches the done target. Once set, the probe is ready to alert.
- **sentFlag**: set only after the notification has been delivered. Before sending, the firmware checks this flag, so the alert goes out once per probe per cook.

The measurements keep running while the meat rests. If a probe cools below target and reheats, the log shows `NOT DONE` and then `DONE` again, but no second notification is sent. That matters for resting brisket in a faux cambo, where the probes stay in to track cooling.

If WiFi is down when a probe reaches target, nothing is sent and the device retries once per cycle (about a minute) until the send succeeds. The retry happens only while the device is online.

## Serial log

On the first crossing you should see, in order:

```
MEAT1 done status -> DONE
MEAT1 DONE flag set: alert due (first time this cook)
ntfy HTTP code: 200
MEAT1 alert sent`
```

A code other than 200 means the send failed. `-1` is usually a network or TLS problem. `401`, `403` or `404` means the topic doesn't match the subscription. `429` means the server is rate-limiting the device, so it will keep retrying.

## Setting up the phone

1. Install the official **ntfy** app by **Philipp Heckel** (App Store or Play Store).  Ignore the copycat versions in App Store
2. Tap **+** and subscribe to your topic (use secret Topic Name you coded) on the default server, `ntfy.sh`.  
3. Allow notifications when iOS or Android asks. On iPhone, also check any Focus mode isn't blocking alerts during the cook.  I added ntfy App as allowed app for all of my focus modes.

Test from a terminal before the cook:

```bash
curl -d "test alert" https://ntfy.sh/your_topic_here
```

## Icons and tap actions

The firmware sends two optional headers with each alert:

- **Icon**: the cloudSmoker2 logo, shown next to the notification text. ntfy supports icons on **Android only**, so iPhone notifications will appear without the logo. This is a limitation of the ntfy app, not the firmware.
- **Click**: tapping the notification opens the ThingSpeak dashboard for your channel. Tap actions work on both iPhone and Android.

The Click link is built from the ThingSpeak channel ID entered on the setup portal. If no channel ID is set, alerts still send, but tapping them does nothing.

## Topic name and security

The topic name is the access control. Anyone who knows it can read the alerts, and ntfy.sh has no authentication on public topics. Treat the topic like a password:

- Store it only in `include/secrets.h`, which is gitignored.
- Use a long random name, for example `openssl rand -hex 12`, prefixed with something recognisable.
- Never commit the real topic to the repository. The templates contain placeholders only.

If a topic is ever committed, rotate it. Changing the name in `secrets.h` is enough, since no account needs revoking.

## Transport

The sender uses HTTPS with `WiFiClientSecure::setInsecure()`. The connection is encrypted, but the server's certificate isn't checked. That's an accepted risk for a notification containing a probe name and a temperature. If the setup ever needs certificate checking, the root certificate for ntfy.sh can be added to the client instead.

## Limits

ntfy.sh limits how many messages a visitor can send per day, and it is unclear to me what the actual limit is as different sources quote different limits. Check the current limit in the ntfy documentation under publishing limitations. A single alert per probe per cook is far below any limit. The retry loop is the only way to approach it, which is why a retry cap is implemented.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No `ntfy HTTP code` line | WiFi not connected at the crossing |
| Code `-1` | Network or TLS failure |
| Code `401`, `403` or `404` | Topic in `secrets.h` doesn't match the subscription |
| Code `429` | Rate limit reached |
| Alert logged as sent, but nothing on phone | Check the app subscription, notification permission and Focus mode |
| No logo on iPhone notification | Icons are Android-only in ntfy |
| Tapping the notification does nothing | No ThingSpeak channel ID set on the setup portal |


### BLE Serial (field troubleshooting)

BLE Serial is a third-party phone app that acts as a Bluetooth Low Energy serial terminal. It has no server or cloud component. The app connects directly to the device over Bluetooth and sends and receives text lines, as a USB terminal does. Nothing passes through the internet, and no account is needed.

Before you can use it, pair the phone with the device using the six-digit pair code. Once paired, the link is encrypted, and the phone can send commands. The phone must be within Bluetooth range of the device, so troubleshooting over BLE is not possible remotely.

For the commands you can send, see the [Serial Commands](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Serial-Commands) page.
````
````



