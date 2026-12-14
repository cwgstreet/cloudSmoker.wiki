# Troubleshooting

This page is organised by what you see. Find the symptom, then check the causes in order. Most problems come down to connections, a probe that doesn't match the spec, or a missing setting.

If the problem persists, collect the serial log (see [Gathering information](#gathering-information)) and open an issue on the [cloudSmoker GitHub repository](https://github.com/cwgstreet/cloudSmoker/issues).

## A probe shows NO DATA

NO DATA means the device can't see a probe in that jack. It isn't a temperature.

1. Check that the probe plug is pushed fully into the jack. An unplugged jack always reads NO DATA.
2. Check the plug stop. A Maverick plug is longer than the jack expects. If the plug stop isn't fitted, the tip may not seat, and the device reads NO DATA. See [Assembly](Assembly#probe-plug-stops).
3. Check the jack's connector inside the enclosure. A lead that has pulled out of its JST housing gives the same symptom. Look at the connector, not just the probe.

## A probe reads, but the temperature looks wrong

The device can't tell a correct probe from an incorrect one, so check these in order:

1. **Probe type.** The probe must be a 1 MΩ thermistor at 25 °C. A 10 kΩ or 100 kΩ probe reads plausible numbers that are wrong. See [Safety and Probes](Safety-and-Probes).
2. **Room-temperature check.** Put all the probes in the same room for a few minutes. They should read the same temperature, within a few degrees.
3. **Calibration.** A probe that was calibrated on a different device, or on a different probe, won't read correctly. Calibrate it again. See [Calibrating Probes](Calibrating-Probes).
4. **Jack and wiring.** Check that the probe is in the jack it was calibrated on. Each jack has its own calibration.

## A probe reports "probe lost"

The device sends this alert when a probe that gave readings earlier in the cook gives no reading for two checks in a row. Check the probe, plug and jack, as in the first section. The alert is sent once for each loss and re-arms when the probe reads again, so a second alert means the probe has dropped out again.

## The encoder doesn't respond, or the display freezes

1. Power off, and check the encoder's connector. A ground wire that has come out of its JST housing can make the encoder stop responding. This happened during the build when the enclosure lid was removed. Reseat the connector, check the crimps, and test again.
2. Check the display's connector if the screen is blank or frozen.
3. If the device still freezes, restart it. A restart during a cook shows the resume prompt. See [Running a Cook](Running-a-Cook#if-the-device-restarts-mid-cook).

## I'm not getting phone alerts

Check these in order:

1. **ntfy topic set.** Go to `Settings` > `Connectivity`. A blank ntfy topic turns phone alerts off, so the device sends nothing.
2. **Topic matches the app.** The topic on the device must match the one you subscribed to in the ntfy app, exactly, including any capitals and underscores.
3. **WiFi connected.** Alerts are sent only when the device is online. Alerts that come up while it's offline are sent after it reconnects.
4. **Test the path.** Use the ntfy web app to send a test message to the topic. If it doesn't reach your phone, the problem is on the phone or the app, not the device.

## Alerts arrive late

An alert can take up to about a minute after the event, because the device checks for done and cooling about once a minute. Alerts raised while the device is offline are sent after it reconnects. This is expected. See [Running a Cook](Running-a-Cook#alerts).

## PIT alert keeps firing

The PIT alert only fires after PIT stays outside its band for five minutes, which prevents false alerts when you open the lid. If it fires repeatedly:

* Check the pit probe is clear of the firebox and sitting at grate height.
* Check the band. A minimum set too close to your cook temperature will fire often.

## ThingSpeak fields stay empty

1. **Write key.** Check the write key on `Settings` > `Connectivity` matches the key for your channel, and that the key isn't blank. A blank key turns ThingSpeak logging off.
2. **Blank fields are normal** for an unplugged probe, and for PIT min when it's set to Off. Check the other fields.
3. **Channel setup.** Check that the channel has eight fields in the order on [ThingSpeak Dashboard](ThingSpeak-Dashboard). Fields in the wrong order upload without error but show the wrong values.
4. **Upload result.** The serial log shows each upload as `ThingSpeak HTTP` followed by a code and an entry number. An entry of 0 means ThingSpeak rejected the update.

## The device won't connect to WiFi, or the setup network doesn't appear

1. **2.4 GHz only.** The ESP32-C3 doesn't connect to 5 GHz networks. Check that your home network has a 2.4 GHz band enabled. See [First Setup](First-Setup).
2. **Password and SSID.** Re-enter the network name and password on `Settings` > `Connectivity`.
3. **Setup network.** The device starts `cloudSmoker_setUp_AP` when it can't join a saved network at power-up. If the network doesn't appear, check the device has finished starting up.
4. **Portal timeout.** The setup portal stays open for three minutes, or until you press hold. If it closes before you finish, reopen it from `Settings` > `Connectivity`.
5. **Offline operation.** The device keeps measuring when it's offline. Alerts and uploads resume after it reconnects.
6. **The setup page doesn't open.** If your phone joins `cloudSmoker_setUp_AP` but gets no IP address (the Wi-Fi settings show only a MAC address), the setup page won't load and you will be unable to enter your network configuratiin, ThingSpeak keys or ntfy topic. Forget the network on the phone and join again. The Wi-Fi settings should then show an address beginning `192.168.4.`.

## The device restarted during a cook

When the device powers up with a cook stored, it shows a resume prompt:

* **Press** to resume the cook with its targets and done flags.
* **Press hold** to restart with new settings.

If the device restarts more than 12 hours after its last saved reading, it closes the cook without asking. The device shows the time as unverified until it connects and gets the time from the network. Until then, cook times and cooling timers may be inaccurate.

## The device switches off during a cook

If the display goes dark during a cook and is unresponsive to the encoder movement, the device has lost power. There are two common causes.

### Power bank switching off

Some power banks switch off when the current they supply drops below a small level for a while. Between ThingSpeak uploads, the device draws very little, so a bank can switch off partway through a cook.

Keep Awake stops this. When it's on, the device runs a short burst of work every eight seconds. The load is small, but it uses some battery.

To turn it on, go to `Settings` > `Keep Awake`, select On, and press. It takes effect immediately and is kept between cooks. It's off by default, so turn it on only if your bank switches off.

### Overheating

Heat can shut down the device or the power bank. Keep both in shade, away from the cooker and out of direct sun. A bank left in the sun, or close to the firebox, can overheat and cut its output.

If the device switches off on a hot day, move it and the bank into shade and let them cool. Then restart the device. If a cook was stored, the device shows the resume prompt. See [Running a Cook](Running-a-Cook#if-the-device-restarts-mid-cook).

## The power bank alert says the bank may not last

The alert means the bank's estimated charge won't last a 14-hour cook at the current draw. It's an estimate, not a measurement.

* Check the capacity and charge are correct in `Settings` > `Power Bank`. A wrong capacity gives a wrong estimate.
* Swapping the bank reboots the device.  If you've changed banks mid-cook, Double Press on startup `Resume Cook` screen, then select `New Bank` on the `Cook Options` menu. 

## Rail Voltage shows "no device"

The Rail Voltage screen shows "no device" when the device can't find its power monitor. Check the I2C connections to the INA226. See [I2C Design and Level Shifting](I2C-Design-and-Level-Shifting).

## Update failed or Cook running

See [Updates](Updates#check-update-results) for each result and what to do.

## Gathering information

If you need help, these details make the problem quicker to find:

* The symptom, and the step where it started, such as after a power cycle or a probe change.
* The probe types and their resistance, if you know it.
* The firmware version, shown in the serial log at start-up.
* The serial log, captured with a serial monitor when the problem happens. Connect the device over USB and open the monitor before you restart it, since the log is lost on a reboot.

<!-- IMAGE: resume prompt on power-up -->
<!-- IMAGE: NO DATA on an empty probe jack -->