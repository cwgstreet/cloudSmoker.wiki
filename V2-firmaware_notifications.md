# Notification Alerts with ntfy.sh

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