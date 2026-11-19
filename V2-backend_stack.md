
## Backend Services

The cloudSmoker2 device relies on three services outside the device. 
  1) ThingSpeak handles the cloud dashboard. See more [here])https://github.com/cwgstreet/cloudSmoker/wiki/V2-ThingSpeak_Cloud_Dashboard)
  2) ntfy for push notifications
  3) BLE Serial for field troubleshooting (power users only).  

All are 3rd party public services and do not require a server of your own.

### ntfy (push notifications)

[ntfy](https://ntfy.sh) is an open-source publish and subscribe service. The device sends a short message to a named topic, and the ntfy app on your phone, or a browser tab, receives it as a push notification. The public server at ntfy.sh is free and requires no account. You can run your own server, but this is optional.

The device only publishes to a topic, so the one setting you choose is the topic name.


#### Creating Your Unique ntfy Topic

To prevent your notifications from colliding with another user's, give your topic a recognizable prefix followed by a random six-digit code (for example, `cloudSmoker2_482910`).

1. Open the [ntfy web app](https://ntfy.sh) and click **Subscribe to topic**.
2. Click the **Generate name** button to create a random string.
3. Click inside the topic text box, replace the generated text with `cloudSmoker2_` followed by six random numbers (or keep the generated suffix after your prefix), and click **Subscribe**.

> [!NOTE]
> 
> **Privacy & Security:** Topics on public ntfy servers are not password-protected—anyone who knows or guesses your topic name can read or send messages to it. Adding six random digits prevents accidental overlaps, but if you are sending sensitive alerts, use a longer random suffix (e.g., 12+ characters).
>


### BLE Serial (field troubleshooting)

BLE Serial is a third-party phone app that acts as a Bluetooth Low Energy serial terminal. It has no server or cloud component. The app connects directly to the device over Bluetooth and sends and receives text lines, as a USB terminal does. Nothing passes through the internet, and no account is needed.

Before you can use it, pair the phone with the device using the six-digit pair code. Once paired, the link is encrypted, and the phone can send commands. The phone must be within Bluetooth range of the device, so troubleshooting over BLE is not possible remotely.

For the commands you can send, see the [Serial Commands](https://github.com/cwgstreet/cloudSmoker/wiki/V2-Serial-Commands) page.
````
````