---
date:
  created: 2026-12-21
categories:
  - Blog
---

# Our Christmas tree has an ECU

For the last post of the year, we did what a telemetry team does with a Christmas tree. One of the developers on the ATLAS team kindly donated his tree to the cause. We gave it an ECU, streamed it into ATLAS, and built a workbook to watch it through December.

The ECU is TreeCU, a small logger that sits under the tree and measures the room's temperature, pressure and humidity, plus the water in the tree stand. A Raspberry Pi reads the sensors and records the measurements. We spent November and early December testing it in the office. The tree went live on 14 December, and every finding below comes from the 10,653 readings since then.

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

A small Python bridge reads new rows and writes them into an [RTA server](https://docs.atlas.motionapplied.com/developer-resources/rta/worked-guide/) over gRPC. Alongside the four raw channels, it adds nine derived channels and the events described below. ATLAS connects to RTA's REST endpoint like any other data source.

The bridge writes two kinds of session: one long, open session for the whole season, and a closed session for each day. In the season session every UTC day is a lap, so the tree's first week arrives in ATLAS as laps 37 to 44: the earlier laps are from office testing. That choice shapes everything that follows, because every per-lap display in ATLAS becomes a per-day display for free.

??? tip "Building your own RTA connection? Here are a few setup tips"

    If you're writing your own RTA configuration, these are the settings worth checking first when ATLAS doesn't show what you expect:

    - **The parameter browser is empty.** The app definition needs an `"rda": {"ownerId": 65535, "support": "notSupported"}` block. Without it, ATLAS treats every parameter as restricted and hides it.
    - **Every trace sits at zero.** An identity [rational conversion](https://docs.atlas.motionapplied.com/developer-resources/rta/worked-guide/configuration/conversions/) is `[0, 1, 0, 0, 0, 1]`, which is (0·x² + 1·x + 0) / (0·x² + 0·x + 1). With the 1 in the wrong slot of the denominator, every value converts to zero.
    - **Parameters appear but no values do.** A session needs at least one lap marker before ATLAS plots anything, including a session that's still live. Laps are markers with category `Laps` and type `Lap`.
    - **A config change doesn't show up.** The server keeps the first config written under an ID and won't replace it. Give every revision of the parameter list a new config ID.
    - **The session list starts returning HTTP 500.** If the server logs `prepared statement "_pN" does not exist`, add `Pooling=false` to the Postgres connection string.

## The mystery of the disappearing water

The water channel was the one we most wanted, and at first it looked unusable. Plotted raw, it jumped between 0 and 70 all day.

<figure markdown="span">
  ![Histogram display of the raw water level since 14 December: 48% of readings at 0, with most of the rest between 50 and 95](assets/treecu/histogram.jpg)
  <figcaption>The Histogram revealed a suspicious spike at zero.</figcaption>
</figure>

A Histogram display of the raw values was the first clue. **Almost half the readings are exactly 0**, and the rest sit between 50 and 95 in steps of 5, bunched at 70. Almost nothing falls between 0 and 50.

Of 347 runs of zeros, 249 started immediately after a reading of 70 and 246 ended immediately before one. Water doesn't drain from 7 cm to nothing and back inside a minute, and our tree donor confirmed that the stand had plenty of water. For this dataset, the zeros point to dropouts rather than an empty stand.

The sensor is a [Seeed Grove Water Level Sensor](https://wiki.seeedstudio.com/Grove-Water-Level-Sensor/): a 10 cm strip of 20 capacitive pads, about 5 mm each, so every 5% represents one pad. The logger uses the highest pad above a threshold to calculate the level. A zero on its own doesn't tell us whether the stand is empty or the sensor has failed to detect water; that needs an independent check.

This is a useful example of how ATLAS can help identify a possible sensor or connection fault. The waveform showed the sudden changes, the Histogram made the unusual distribution obvious, and checking the stand gave us something independent to compare against. Together, they pointed us towards investigating the measurement system rather than asking someone to water the tree. They didn't tell us exactly where the fault was: the sensor, its connections and its threshold would all be worth checking.

### Making the data useful

Ordinary smoothing wouldn't fix that, because a low-pass filter averages the zeros in and can draw the water level much lower than it is. Instead, we made the derived channels account for reading quality. The bridge computes them as the data arrives, using only past readings:

- **`WaterReadingOK`**: a text conversion in the RTA config labels each reading OK or DROPOUT.
- **`WaterDepth`**: the median of the valid readings in the last hour, in centimetres. It holds steady through dropouts and updates only when there are at least five valid readings.
- **`WaterSensorDropout`**: the share of the last 30 minutes' readings that came back as 0.
- **`HoursSinceValidLevel`**: the time since the sensor last returned a level.

<figure markdown="span">
  ![Water level waveform for 14 to 21 December: raw readings as grey dots, mostly along zero, with the gold WaterDepth trace holding between 7 and 9 cm all week](assets/treecu/hydration.jpg)
  <figcaption>Raw readings in grey; the quality-aware water depth in gold.</figcaption>
</figure>

The same rules raise RTA events: *Water sensor dropout* when more than half the last 30 minutes is missing, *Water sensor blind 6 h* when there's been no valid level for six hours, and *Water level low* when valid readings put the water under 5 cm. Taking a median over at least five valid readings makes `WaterDepth` less sensitive to an isolated low reading. The bridge uses past readings for both live and historical calculations, so the two agree.

!!! note "A held reading isn't a fresh reading"
    `WaterDepth` can become stale during a long dropout. It tells us the last estimated level, not what is in the stand now.

## The tree has plenty of water

<figure markdown="span">
  ![Summary display for laps 37 to 43, 14 to 20 December, with daily min, max and mean for every channel](assets/treecu/daily-laps.jpg)
  <figcaption>One lap per day makes the Summary display a daily report.</figcaption>
</figure>

This is a Summary display set to Min, Max and Mean for each lap, which here means each day. The `WaterDepth` columns summarise the usable readings: the minimum is 6.5 cm, and the daily mean stays between 7.0 and 7.7 cm. Those estimates and our donor's independent check tell a much more reassuring story than the raw zeros.

The interesting channel turned out to be the sensor itself:

| Days | Readings lost | What we saw |
|---|---|---|
| 14–15 Dec | 1% | The sensor read almost every minute. |
| 16–19 Dec | 36–65% | Dropouts arrive in bursts, usually leaving a reading of 70 and returning to it. |
| 20 Dec | 95% | The sensor has read a level for about one minute in twenty. |
| 21 Dec, through mid-morning | 97% | Almost all readings are being treated as dropouts. |

<figure markdown="span">
  ![Sensor health waveform: WaterSensorDropout climbs from near zero on 14 December to almost 100% by 20 December, while HoursSinceValidLevel ramps up through the nights](assets/treecu/dropout.jpg)
  <figcaption>Dropouts increased through the week, with long blind spells overnight.</figcaption>
</figure>

The dropouts are worst overnight, when the room is coolest, but the correlation with temperature is only −0.29; that doesn't establish a cause. The *Water sensor blind 6 h* event has fired twice, at 06:40 on 19 December and 05:28 on 20 December. Earlier "thirsty tree" alarms had fired on those same mornings. The better explanation was that the sensor couldn't give us a reliable level, not that the tree was running dry before breakfast.

The resolution limits what else we can say. With 5 mm pads that also flicker near the surface, the level wanders between 7 and 9 cm at all hours, including 02:30 when nobody is topping anything up. At that resolution a tree's drinking rate is lost in the noise. The available estimates stay above the low alarm, but they can't verify the level during a long blind spell or tell us how fast the tree drinks. Checking the connections, cleaning the pads and revisiting the readout's touch threshold are first on the list for next year.

## The room around the tree

<figure markdown="span">
  ![Climate page for 14 to 21 December: temperature and moisture, the TreeVPD and DewPointMargin functions, a humidity versus temperature scatter and a loadmap](assets/treecu/climate.jpg)
  <figcaption>The climate page puts temperature, humidity and derived functions side by side.</figcaption>
</figure>

The room has averaged **18.9 °C** since 14 December, between 16.6 °C and 21.4 °C. It's coolest around 05:00 at 17.7 °C, and is almost 2 °C warmer by 07:00. Humidity has averaged **55%**.

Two ATLAS functions, built in the Function Editor from temperature and humidity, translate that into what it means for a cut tree:

- `TreeVPD` is vapour pressure deficit: how hard the air pulls water out of the needles. It has stayed low, averaging 0.97 kPa, which is kind to a cut tree. It has crept up from 0.90 kPa on 15 December to 1.02 kPa today, as absolute humidity fell from 9.6 to 8.1 g/m³. The air in the room is slowly getting drier.
- `DewPointMargin` is temperature minus dew point. Its lowest value was 7.0 °C, suggesting the room air was comfortably away from condensation at the measured temperature.

The barometer had the most dramatic week. Pressure fell from 1020.8 hPa at 09:58 on 15 December to 974.1 hPa at 05:10 on 19 December, dropping as fast as 5.6 hPa in three hours on the way down.

## Displays and alarms

We generated two workbooks using the ATLAS Automation API: a five-page engineering workbook (Overview, Hydration, Climate, Daily laps and Weather & health) and a three-page Christmas presentation (Merry Christmas, Plenty of water and Cosy room). The engineering displays each answer a different question:

- the **Histogram** showed the water channel was a 5% pad count with a spike at zero;
- the **Bit display** and the OK/DROPOUT text conversion show whether each reading is treated as valid, without anyone having to remember what 0 means;
- the **Summary display** with per-lap statistics turned a week of flicker into one row per day;
- the **Event display** lists sensor dropouts, blind spells and logger faults in one place;
- the **Scatterplot** and **Loadmap** show where the room spends its time in temperature and humidity;
- **warning limits** on the Numeric display turn out-of-range values red at a glance.

The alarms live in their own TreeCU group:

- The current *Water level low* alarm fires when `WaterDepth` stays under 5 cm for 30 minutes and places a marker. It hasn't fired since the tree went live.
- *Water sensor blind* is triggered by the RTA event of the same name, which has fired on two nights.
- *Storm incoming* watches for pressure falling more than 3 hPa in three hours, and fired through the drop into the 19 December low.
- *Too warm* fires after 30 minutes above 23 °C. It hasn't fired since the tree went live either.
- *Logger offline* is triggered by an event, and marks outages on the timeline.

The logger-health events earned their place during the office testing. They caught outages, a clock that stepped back when it resynced, and one sensor that froze on a single reading. Since the tree went live, the median interval has been 60.15 seconds, the longest gap about 2.4 minutes, and there have been no clock steps.

<figure markdown="span">
  ![TreeCU Engineering workbook, Overview page for 14 to 21 December: the season waveform, the event log, live values, and an ASCII Christmas tree in the notepad](assets/treecu/overview.jpg)
  <figcaption>The engineering workbook's Overview page, complete with a notepad Christmas tree.</figcaption>
</figure>

## Where it stands

At the time of writing, `WaterSensorDropout` is close to 100% and `WaterDepth` is holding at 7 cm. That held estimate isn't a substitute for checking the stand. For a few days this month, the telemetry pointed to a clear engineering conclusion: our tree donor needed to up his watering game. His alarm log made awkward reading. Then we looked closer at the readings and checked the stand. He has been cleared of all charges, and the water sensor is taking the blame.

For the record, no trees were harmed in this experiment, apart from the obvious bit where it was cut down before we got there. Its donor has been looking after it, despite the sensor's accusations.

That's our last post of the year. From all of us on the ATLAS team, happy holidays, and we hope you get a properly restful break. See you in the new year.
