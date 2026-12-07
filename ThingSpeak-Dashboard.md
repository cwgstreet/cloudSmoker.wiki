# ThingSpeak Dashboard Setup

ThingSpeak receives readings from cloudSmoker2 and shows them as live numbers, gauges and charts. Being able to view your cloudSmoker2 data remotely is one of the most useful features of the device.

This page takes you from having no account to a working dashboard. It takes about 30 minutes.

## 1. Create a ThingSpeak account

1. Go to [thingspeak.com](https://thingspeak.com) and select **Sign Up**. ThingSpeak uses a MathWorks account, so if you already have one, sign in with it.
2. Confirm your email address.

## 2. Create a channel

1. Select **Channels**, then **My Channels**, then **New Channel**.
2. Enter a descriptive name, for example `cloudSmoker2`.
3. Name the fields as shown below. The visualisation code reads fields by number, so the numbers must match.

| Field | Name | Holds |
|---|---|---|
| 1 | Meat1 Probe (degF) | MEAT1 temperature (°F) |
| 2 | Meat1 Done Target (degF) | MEAT1 done target (°F) |
| 3 | Meat2 Probe (degF) | MEAT2 temperature (°F) |
| 4 | Meat3 Probe (degF) | MEAT3 temperature (°F) |
| 5 | Pit Probe (degF) | PIT temperature (°F) |
| 6 | Pit Min Target (degF) | PIT minimum (°F) |
| 7 | Pit Max Target (degF) | PIT maximum (°F) |
| 8 | Power Bank Battery (%) | Charge remaining (%) |

4. Choose the visibility. **Public** lets anyone with the link view the dashboard. **Private** limits viewing to you. The device uploads the same way either way.
5. Leave **Show Channel Location** unchecked, particularly if the dashboard is public.
6. Select **Save Channel**.

## 3. Note your channel ID and keys

1. The channel ID is shown at the top of the channel page.
2. Open the **API Keys** tab.
   - **Write API Key:** enter this in the cloudSmoker2 setup portal. The device uses it to upload readings. Keep it private, even on a public channel, because anyone with it can write data to your channel. A blank key turns cloud logging off.
   - **Read API Key:** used by the MATLAB visualisations below. Keep it private too.

## 4. Add number and gauge widgets

1. Open the channel's **Private View** and select **Add Visualization**.
2. Add a **Numeric Display** for each of fields 1, 3, 4 and 5:
   1. Select **Numeric Display** as the widget type.
   2. Enter a **Name**, for example `Meat1 temperature`.
   3. Choose the **Field**, for example `Field 1`.
   4. Set the **Update Interval** to `60` seconds, matching the device's upload rate. The Update Interval sets how often the dashboard refreshes. It does not change how often the device uploads, which is fixed at 60 seconds in the firmware.
   5. Enter the **Units**, for example `deg F`.
   6. Select **Integer** as the **Data Type**. Temperatures from the device don't need decimal places on the display.
   7. Select **Save**.
3. Add a **Gauge** for the power bank:
   1. Select **Gauge** as the widget type, and choose field 8.
   2. Set the minimum to `0` and the maximum to `100`.
   3. Set the units to `%`.
   4. Set the colour zones:

      | Range | Colour |
      |---|---|
      | 0 to 15 % | Red |
      | 15 to 30 % | Yellow |
      | 30 to 100 % | Green |

   5. Select **Save**.

If the channel is public, check that **Public View** shows the same widgets.

## 5. Add the MATLAB visualisations

1. Go to **Apps**, then **MATLAB Visualization**, then **New**.
2. Paste in the code below for each chart.
3. Replace `channelID` and `readKey` with your own values.
4. Save the visualisation and add it to your dashboard.

### How the charts handle gaps

The device can lose its connection during a cook, for example when a power bank is swapped. The charts are built to cope with that.

- **Cook start.** A new cook starts after a gap of more than 3 hours in the uploads. Each chart shows only the latest cook.
- **Short outages.** A gap of minutes is bridged by a straight line between the last reading and the next one. The chart does not shade or mark the outage, so a long outage appears as a steep slope.
- **Blank rows.** Rows with no probe reading are ignored. Blank rows are not treated as cook data, so they don't move the start of the chart.
- **Unplugged probes.** A probe with no readings draws no line, but its name still appears in the legend.
- **Target line.** The MEAT1 target is