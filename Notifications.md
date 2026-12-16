# Notifications

cloudSmoker2 sends push notifications to your phone through [ntfy](https://ntfy.sh), an open-source publish and subscribe service. The device publishes each alert to one topic, and the ntfy app on your phone receives it. The public server at ntfy.sh is free and needs no account. You can run your own ntfy server, but this is optional.

The only setting you choose is the topic name. This page covers choosing it, what each alert means, how the device delivers alerts, and what to check when one doesn't arrive. For the full alert behaviour during a cook, see [Running a Cook](Running-a-Cook#alerts).

## Choosing a topic

On first boot, if no topic is saved, the device creates one in the form `cloudSmoker2-` followed by eight random digits, for example `cloudSmoker2-40718352`. It prints the topic in the serial log as `ntfy topic:`.

To use your own topic, open `Settings` > `Connectivity` and enter it in the setup portal. Use a recognisable prefix and a longer random suffix than the default. Eight digits are enough to avoid accidental overlap, but anyone who guesses a topic can read its alerts, so use 12 or more random characters if the alerts matter to you.

Topics are stored on the device, not in the firmware, so a device built from the repository has no topic in its code. A blank topic turns all phone alerts off.

To subscribe, open the ntfy app, tap **+**, and enter the same topic on the default server, `ntfy.sh`. The app's **Generate name** button creates a random topic if you'd like one.

## Alerts

Alerts are sent from the device to the ntfy topic you set in [First Setup](First-Setup). Each alert fires once per event. A blank topic turns all phone alerts off. Alerts that come up while the device is offline are sent once it reconnects, except the restart alert, which isn't sent while offline.

| Alert | When it fires | Notes |
|:--- |:--- |:--- |
| PIT out of band | PIT stays below the minimum or above the maximum for 5 minutes | One alert per excursion. Clears when PIT returns inside the band. |
| Meat done | A meat probe reaches its done target | Once per probe per cook. Does not repeat if the probe cools and reaches the target again. |
| Cooling warning | During a meat rest, a probe that has been at or above 150°F since it was done falls below 150°F | Once per cool-down. Re-arms when the probe rises above 150°F again. |
| Cooling danger | During a meat rest, a cut's probe falls to 140°F | Once per cool-down. Gives the minutes left before the discard reminder. Follows USDA food safety guidelines. |
| Discard reminder | During a meat rest, a probe has been below 140°F for two hours | Once per cool-down. Only sent when the clock is set. Follows USDA food safety guidelines. |
| Probe lost | A probe that gave data earlier in the cook gives no reading for two checks | Once per loss. Re-arms when the probe reads again. |
| Power bank | The estimated charge won't last a 14-hour cook at the current draw | Once per cook, checked from 10 minutes after the cook starts. |
| Restart during cook | The device restarts with a cook still stored | Once per restart. |

The 5-minute delay on the PIT alert stops false alerts when you open the lid. If the PIT alert keeps firing, check that the pit probe is clear of the firebox and sitting at grate height.

The device checks for done and cooling about once a minute, so an alert can arrive up to a minute after the event.

Cooling alerts apply only during a meat rest, which the device treats as the time after a probe reaches its done target. A probe that has been at or above 150°F since it was done is the trigger for the cooling warning, so a cut that never gets that hot, for example a small piece pulled early, gets no cooling alerts. If the clock isn't set, the cooling danger alert says to store or reheat now and discard if in doubt, and the discard reminder isn't sent. Reheating a probe above 141°F clears its cool-down timer, so a later cool-down can alert again.

A probe that is unplugged is excluded from all alerts and shows NO DATA instead.

### Example alert text

These are the messages you'll see on your phone:

```
MEAT1 reached 203F (target 203F)
PIT out of range: 215F (band 225-250F for 5 min)
MEAT1 at 149F: approaching danger zone. Act now: wrap, cool, then store or reheat.
MEAT1 fell below 140F 12 minutes ago. Store or reheat within 108 minutes.
MEAT1 has been below 140F for over 2 hours. USDA recommends discarding it due to food safety concerns.
MEAT2 probe lost during cook: no reading for 2 checks. Check the probe and jack.
Power bank may not last a 14 h cook: estimated 9 h left at 350 mA
cloudSmoker2 restarted during a cook. Resume prompt is waiting on the device: press to resume, hold to restart.
```

## Delivery and retries

Each alert is a single HTTPS request to the topic. Every alert the device sends includes two optional headers:

- **Icon:** the cloudSmoker2 logo, shown next to the message. ntfy shows icons on Android only, so iPhone notifications appear without the logo. This is a limit of the ntfy app.
- **Click:** tapping the notification opens your ThingSpeak channel's private view. The link is built from the ThingSpeak channel ID entered on the setup portal. Without a channel ID, the alert still sends, but tapping it does nothing.

If a send fails, the device tries again on a later check, but only while it's online. The done, PIT and power bank alerts stop after 10 send attempts for the cook, so a bad topic or a dead server can't keep the device retrying forever. Failed attempts made while offline don't count towards the 10.

The serial log shows each attempt. On the first crossing of a done target, you should see lines like these, in order:

```
MEAT1 done status -> DONE
MEAT1 DONE flag set: alert due (first time this cook)
ntfy HTTP code: 200
MEAT1 alert sent
```

## Security

The topic name is the only access control. ntfy.sh doesn't require a password for public topics, so anyone who knows or guesses the topic can read its alerts or send messages to it. Use a long random name, and don't publish your topic in photos, posts or a public repository. If a topic is exposed, change it on the setup portal and subscribe to the new name in the app.

The device connects to ntfy.sh over HTTPS but doesn't check the server's certificate. The connection is encrypted, so the risk is limited to a third party impersonating the server. The message contains only a probe name and a temperature, so the project accepts that risk for a hobbyist device.

## Testing a topic from a computer

Before a cook, check that the topic reaches your phone. From a terminal:

```bash
curl -d "test alert" https://ntfy.sh/your_topic_here
```

The message should arrive in the app within a few seconds. If it doesn't, check the subscription and the phone's notification settings before you look at the device.

## Phone setup

1. Install the official **ntfy** app by Philipp Heckel from the App Store or Google Play. Other apps with the same name may be copies.
2. Subscribe to your topic on the default server, `ntfy.sh`.
3. Allow notifications when the phone asks. On iPhone, check that any Focus mode isn't blocking the ntfy app during the cook.

## Troubleshooting

| Symptom | Likely cause |
|:--- |:--- |
| No `ntfy HTTP code` line in the serial log | WiFi wasn't connected when the alert came up |
| HTTP code `-1` | Network or TLS failure |
| HTTP code `401`, `403` or `404` | The topic on the device doesn't match the one you subscribed to |
| HTTP code `429` | The server is rate-limiting the device. Each attempt counts towards the 10-attempt limit |
| The log says the alert was sent, but nothing arrives | Check the app subscription, notification permission and Focus mode |
| No logo on an iPhone notification | Icons are Android-only in the ntfy app |
| Tapping the notification does nothing | No ThingSpeak channel ID is set on the setup portal |
| Alerts stop after several failures | The 10-attempt limit has been reached for that alert in this cook |

For limits on how many messages ntfy.sh allows, check the ntfy documentation for publishing limits. A cook sends far fewer messages than those limits, so the retry limit is the only control that matters for the device.