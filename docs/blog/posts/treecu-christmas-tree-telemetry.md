---
date:
  created: 2026-12-21
categories:
  - Blog
---

# Our Christmas tree has an ECU

For the last post of the year, we did what a telemetry team does with a Christmas tree. One of the developers on the ATLAS team kindly donated his tree to the cause. We gave it an ECU, streamed it into ATLAS, and built a workbook to watch it through December.

The ECU is TreeCU, a small logger that sits under the tree and measures the room's temperature, pressure and humidity, plus the water in the tree stand. We spent November and early December testing it in the office. The tree went live on 14 December, and every finding below comes from the 10,653 readings since then.

<!-- more -->

## From a MySQL table to ATLAS

The logger writes a row to a MySQL table about once a minute, and knows nothing about ATLAS. It didn't need to:

```mermaid
flowchart LR
    L[TreeCU logger] -->|one row a minute| M[(MySQL)]
    M -->|polled every 60 s| B[Python bridge]
    B -->|raw and derived channels,<br/>laps, events| R[rta-server<br/>gRPC]
    R --> P[(Postgres)]
    R -->|REST| A[ATLAS]
```

A small Python bridge reads new rows and writes them into an [RTA server](https://docs.atlas.motionapplied.com/developer-resources/rta/worked-guide/) over gRPC. It also adds the derived channels and events described below. ATLAS connects to RTA's REST endpoint like any other data source.

The bridge writes two kinds of session: one long, open session for the whole season, and a closed session for each day. In the season session every UTC day is a lap, so the tree's first week arrives in ATLAS as laps 37 to 44. That choice shapes everything that follows, because every per-lap display in ATLAS becomes a per-day display for free.

### Things that catch people out with RTA

If you're writing your own RTA configuration, these are the settings worth checking first when ATLAS doesn't show what you expect:

- **The parameter browser is empty.** The app definition needs an `"rda": {"ownerId": 65535, "support": "notSupported"}` block. Without it, ATLAS treats every parameter as restricted and hides it.
- **Every trace sits at zero.** An identity [rational conversion](https://docs.atlas.motionapplied.com/developer-resources/rta/worked-guide/configuration/conversions/) is `[0, 1, 0, 0, 0, 1]`, which is (0·x² + 1·x + 0) / (0·x² + 0·x + 1). With the 1 in the wrong slot of the denominator, every value converts to zero.
- **Parameters appear but no values do.** A session needs at least one lap marker before ATLAS plots anything, including a session that's still live. Laps are markers with category `Laps` and type `Lap`.
- **A config change doesn't show up.** The server keeps the first config written under an ID and won't replace it. Give every revision of the parameter list a new config ID.
- **The session list starts returning HTTP 500.** If the server logs `prepared statement "_pN" does not exist`, add `Pooling=false` to the Postgres connection string.

## Normalising the water sensor

The water channel was the one we most wanted, and at first it looked unusable. Plotted raw, it jumped between 0 and 70 all day.

![Histogram display of the raw water level since 14 December: 48% of readings at 0, most of the rest between 65 and 90](assets/treecu/histogram.jpg)

A Histogram display of the raw values was the first clue. Almost half the readings are exactly 0, and the rest sit between 50 and 95 in steps of 5, bunched at 70. Almost nothing falls between 0 and 50. Water doesn't drain from 7 cm to nothing and back inside a minute, so the zeros had to be coming from the sensor rather than the stand.

The sensor is a [Seeed Grove Water Level Sensor](https://wiki.seeedstudio.com/Grove-Water-Level-Sensor/): a 10 cm strip of 20 capacitive pads, about 5 mm each, so every 5% is one pad. Its readout counts covered pads from the bottom up and stops at the first one it can't detect. If the bottom pad misses a reading, the count stops at zero, whatever the pads above it say. A 0 doesn't mean an empty stand. It means no reading.

Smoothing wouldn't fix that, because a low-pass filter averages the zeros in and draws the water level at half its real height. So rather than filter the channel, we changed what it means. The bridge computes these channels as the data arrives, using only past readings:

- `WaterReadingOK`, which a text conversion in the RTA config labels OK or DROPOUT for every reading;
- `WaterDepth`, in centimetres, the median of the valid readings in the last hour, held steady through dropouts;
- `WaterSensorDropout`, the share of the last 30 minutes' readings that came back as 0;
- `HoursSinceValidLevel`, the time since the sensor last returned a level.

![Water level waveform for 14 to 21 December: raw readings as grey dots, mostly along zero, with the gold WaterDepth trace holding between 7 and 9 cm all week](assets/treecu/hydration.jpg)

The same rules raise RTA events: *Water sensor dropout* when more than half the last 30 minutes is missing, *Water sensor blind 6 h* when there's been no valid level for six hours, and *Water level low* when valid readings put the water under 5 cm. `WaterDepth` waits for five valid readings in the hour before it moves, so a stray low reading can't set off the alarm on its own. Because the history and the live data both come from the same bridge code, the two always agree.

## The tree has plenty of water

![Summary display for laps 37 to 43, 14 to 20 December, with daily min, max and mean for every channel](assets/treecu/daily-laps.jpg)

This is a Summary display set to Min, Max and Mean for each lap, which here means each day. The `WaterDepth` columns tell the stand's story in one line: the minimum never drops below 6.5 cm, and the daily mean stays between 7.0 and 7.7 cm. The tree has had plenty of water all week. When we asked, our donor confirmed it: the stand still has loads of water in it.

The interesting channel turned out to be the sensor itself:

| Days | Readings lost | |
|---|---|---|
| 14–15 Dec | 1% | The sensor read almost every minute. |
| 16–19 Dec | 36–65% | Dropouts arrive in bursts, usually leaving a reading of 70 and returning to it. |
| 20 Dec | 95% | The sensor has read a level for about one minute in twenty. |

![Sensor health waveform: WaterSensorDropout climbs from near zero on 14 December to almost 100% by 20 December, while HoursSinceValidLevel ramps up through the nights](assets/treecu/dropout.jpg)

The dropouts are worst overnight, when the room is coolest, but temperature only explains a little of it: the correlation is −0.29. The *Water sensor blind 6 h* event has fired twice, at 06:40 on 19 December and 05:28 on 20 December. If we'd trusted the raw channel, those would have read as the tree running dry before breakfast.

The resolution limits what else we can say. With 5 mm pads that also flicker near the surface, the level wanders between 7 and 9 cm at all hours, including 02:30 when nobody is topping anything up. At that resolution a tree's drinking rate is lost in the noise. We know the stand has stayed well above the low alarm. We can't yet say how fast the tree drinks. Cleaning the pads and revisiting the readout's touch threshold are first on the list for next year.

## The room around the tree

![Climate page for 14 to 21 December: temperature and moisture, the TreeVPD and DewPointMargin functions, a humidity versus temperature scatter and a loadmap](assets/treecu/climate.jpg)

The room has averaged 18.9 °C since 14 December, between 16.6 °C and 21.4 °C. It's coolest around 05:00 at 17.7 °C, and is almost 2 °C warmer by 07:00. Humidity has averaged 55%.

Two ATLAS functions, built in the Function Editor from temperature and humidity, translate that into what it means for a cut tree:

- `TreeVPD` is vapour pressure deficit: how hard the air pulls water out of the needles. It has stayed low, averaging 0.97 kPa, which is kind to a cut tree. It has crept up from 0.90 kPa on 15 December to 1.02 kPa today, as absolute humidity fell from 9.6 to 8.1 g/m³. The air in the room is slowly getting drier.
- `DewPointMargin` is temperature minus dew point. Its lowest value was 7.0 °C, so there was no risk of condensation on the logger.

The barometer had the most dramatic week. Pressure fell from 1020.8 hPa on 15 December to 974.1 hPa at 05:10 on 19 December, dropping as fast as 5.6 hPa in three hours on the way down.

## Displays and alarms

The engineering workbook uses almost every display type ATLAS has, each picked for a question a waveform couldn't answer:

- the **Histogram** showed the water channel was a 5% pad count with a spike at zero;
- the **Bit display** and the OK/DROPOUT text conversion show whether each reading arrived, without anyone having to remember what 0 means;
- the **Summary display** with per-lap statistics turned a week of flicker into one row per day;
- the **Event display** lists sensor dropouts, blind spells and logger faults in one place;
- the **Scatterplot** and **Loadmap** show where the room spends its time in temperature and humidity;
- **warning limits** on the Numeric display turn out-of-range values red at a glance.

The alarms live in their own TreeCU group:

- *Water level low* fires when `WaterDepth` stays under 5 cm for 30 minutes and places a marker. It hasn't fired since the tree went live.
- *Water sensor blind* is triggered by the RTA event of the same name, which has fired on two nights.
- *Storm incoming* watches the three-hour pressure trend, and fired through the drop into the 19 December low.
- *Too warm* fires after 30 minutes above 23 °C. It hasn't fired since the tree went live either.
- *Logger offline* is triggered by an event, and marks outages on the timeline.

The logger-health events earned their place during the office testing. They caught outages, a clock that stepped back when it resynced, and one sensor that froze on a single reading. Since the tree went live, the logger has recorded every 60 seconds with no gap longer than a few minutes and no clock steps.

![TreeCU Engineering workbook, Overview page for 14 to 21 December: the season waveform, the event log, live values, and an ASCII Christmas tree in the notepad](assets/treecu/overview.jpg)

## Where it stands

At the time of writing, `WaterSensorDropout` is close to 100% and `WaterDepth` is holding at 7 cm. For a few days this month, the telemetry pointed to a clear engineering conclusion: our tree donor needed to up his watering game. His alarm log made awkward reading. Then we read the sensor's datasheet. He has been cleared of all charges, and the water sensor is taking the blame.

For the record, no trees were harmed in this experiment, apart from the obvious bit where it was cut down before we got there. It has been well looked after since, with a full stand all week.

That's our last post of the year. From all of us on the ATLAS team, happy holidays, and we hope you get a properly restful break. See you in the new year.
