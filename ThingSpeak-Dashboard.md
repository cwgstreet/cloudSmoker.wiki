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
- **Target line.** The MEAT1 target is taken from the same rows as the probe readings, so it starts and stops with the cook.

### Meat temperature plot

```matlab
% cloudSmoker2: Meat temperature visualisation

channelID = 0;              % replace with your channel ID (a number)
readKey   = 'YOUR_READ_KEY'; % replace with your Read API Key

% Configuration
historyHours = 24;   % how far back to look
sessionHours = 3;    % gap longer than this = a new cook: plot from here on
padMinutes   = 2;    % space either side of the data on the time axis

endTime   = datetime('now');
startTime = endTime - hours(historyHours);

[data, t] = thingSpeakRead(channelID, ...
    'Fields', [1 2 3 4], ...
    'DateRange', [startTime endTime], ...
    'ReadKey', readKey);

% Keep only rows with at least one meat probe reading. The target field is
% not counted, so a row with only a target value is not treated as cook data.
hasMeat = ~all(isnan(data(:, [1 3 4])), 2);
data = data(hasMeat, :);
t = t(hasMeat);

if isempty(t)
    disp('No meat data in the last 24 hours.');
    return;
end

% Put samples in time order
[t, order] = sort(t);
data = data(order, :);

% Keep only the latest session (data since the last long gap)
gapMin = minutes(diff(t));
sessionStart = [true; gapMin > sessionHours * 60];
sessionId = cumsum(sessionStart);
inSession = sessionId == sessionId(end);
data = data(inSession, :);
t = t(inSession);

meat1  = data(:,1);
target = data(:,2);
meat2  = data(:,3);
meat3  = data(:,4);

figure;
hold on

plot(t, meat1,  'Color', [0.0 0.35 1.0], 'LineWidth', 2.5);
plot(t, meat2,  'Color', [1.0 0.4 0.0],  'LineWidth', 2.5);
plot(t, meat3,  'Color', [0.0 0.6 0.2],  'LineWidth', 2.5);
plot(t, target, '--', 'Color', [0.9 0.0 0.0], 'LineWidth', 2.5);

hold off

% Axis limits from the data only
allY = [meat1; meat2; meat3; target];
allY = allY(~isnan(allY));
ylim([min(allY) - 5, max(allY) + 5]);
xlim([t(1) - minutes(padMinutes), t(end) + minutes(padMinutes)]);

legend('MEAT1', 'MEAT2', 'MEAT3', 'MEAT1 target', 'Location', 'best');

title(sprintf('Meat temperatures (F), cook since %s', datestr(t(1), 'HH:MM dd-mmm')));
ylabel('Temperature (F)');
xlabel('Time');
grid on;
```

### PIT temperature vs target range

```matlab
% cloudSmoker2: PIT temperature visualisation

channelID = 0;              % replace with your channel ID (a number)
readKey   = 'YOUR_READ_KEY'; % replace with your Read API Key

% Configuration
historyHours = 24;   % how far back to look
sessionHours = 3;    % gap longer than this = a new cook: plot from here on
padMinutes   = 2;    % space either side of the data on the time axis

endTime   = datetime('now');
startTime = endTime - hours(historyHours);

[data, t] = thingSpeakRead(channelID, ...
    'Fields', [5 6 7], ...
    'DateRange', [startTime endTime], ...
    'ReadKey', readKey);

% Keep only rows with a PIT reading. Rows with blank PIT are not cook data.
hasPit = ~isnan(data(:,1));
data = data(hasPit, :);
t = t(hasPit);

if isempty(t)
    disp('No PIT data in the last 24 hours.');
    return;
end

% Put samples in time order
[t, order] = sort(t);
data = data(order, :);

% Keep only the latest session (data since the last long gap)
gapMin = minutes(diff(t));
sessionStart = [true; gapMin > sessionHours * 60];
sessionId = cumsum(sessionStart);
inSession = sessionId == sessionId(end);
data = data(inSession, :);
t = t(inSession);

pit  = data(:,1);
pmin = data(:,2);
pmax = data(:,3);

figure;
hold on

% Acceptable band, drawn behind the lines. Only where both limits exist.
ok = ~isnan(pmin) & ~isnan(pmax);
hasBand = any(ok);
if hasBand
    hBand = fill([t(ok); flipud(t(ok))], ...
                 [pmin(ok); flipud(pmax(ok))], ...
                 [1 0.97 0.75], 'EdgeColor', 'none');
end

% Max limit as a dashed line, and PIT on top. Each is a single line across the
% whole session, so a dropout is bridged by a straight line between the last
% and next readings.
hMax = plot(t, pmax, '--', 'Color', [0.45 0.45 0.45], 'LineWidth', 1);
hPit = plot(t, pit, 'Color', [0 0.45 1], 'LineWidth', 2.5);

hold off

% Axis limits from the data only
allY = [pit; pmin; pmax];
allY = allY(~isnan(allY));
ylim([min(allY) - 5, max(allY) + 5]);
xlim([t(1) - minutes(padMinutes), t(end) + minutes(padMinutes)]);

% Legend
if hasBand
    legend([hBand hMax hPit], {'Acceptable range', 'Max', 'PIT'}, 'Location', 'best');
else
    legend([hMax hPit], {'Max', 'PIT'}, 'Location', 'best');
end

title(sprintf('PIT temperature (F), cook since %s', datestr(t(1), 'HH:MM dd-mmm')));
ylabel('Temperature (F)');
xlabel('Time');
grid on;
```

## 6. Check it works
- Drag and drop graphs and widgets on the screen to reposition until you have the dashboard reconfigured to display in the order you prefer.
- Within about a minute of the device uploading, the numeric displays show the latest values. The device uploads every 60 seconds.
- If the numeric displays stay empty, check the Write API Key in the setup portal, and that the device is connected to Wi-Fi.
- If a MATLAB chart says `No meat data` or `No PIT data`, either no readings have arrived in the last 24 hours, or the channel ID or Read API Key is wrong.
- A long straight line across a gap in the chart is expected. It means the device was offline and the chart is bridging the gap.

<a href="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/cloudSmoker2_ThingSpeak_dashboard-layout.png">
  <img src="https://raw.githubusercontent.com/cwgstreet/cloudSmoker/main/Images/cloudSmoker2_ThingSpeak_dashboard-layout.png"
       alt="cloudSmoker2 ThingSpeak Dashboard" width="80%">
</a>

