# Operating vTAG Server

vTAG Server contains 6 tabs plus a bottom control section showing Process State and Progress. All vTAG Server settings are saved within the workbook.

vTAG Server has the following tabs:

- **Settings** – configure vTAGServer
- **Status** – view processing and recording information
- **Reset** – vECU control
- **APP Info** – view information on APPs
- **Log** – view logging output
- **Control section** – operate the model and view progress

![vTAG Server](assets/vtag-server.png)

## Settings Tab

### Live Mode
In Live Mode you can:
- Set the IP address
- Check/uncheck parameter options
- Stop the model

![vTAG Server Settings tab in Live Mode](assets/vtag-settings-live.png)

#### Calc Period
Only available when "Re-run model on cable data" is enabled. Selects the time span of the reprocessed cable data over which the model runs. The options are the same as in Historic Mode: Session, Current Lap, Fastest Lap, All Timed Laps and Current Timebase.

#### Wait for Parameters
The time vTAG Server waits before processing begins. This gives ADS recorders, PGVs and configuration files time to initialise. The default is 30 s.

#### Sync Models with First Sample Timestamp
Recommended for Live Mode. Aligns the vTAG Server model timeline with the incoming TAG telemetry timestamps, which helps ensure timestamps match between the physical TAG unit and the virtual model.

#### Re-run Model on Cable Data
Intended for race environments using RF telemetry and Ethernet Wirelink.

- Reprocesses the complete cable data after it becomes available.
- Allows calculations to be performed using the complete logged dataset rather than RF telemetry alone.
- When enabled, the VTS recorder records during the ATLAS wire-link upload and generates a new .ssv file.
- The default cable data wait time is 60 s.

#### Live Mode Data Capture Point

In live mode, vTAG reads car data from ATLAS while it is still arriving and feeds it into the model. This setting chooses how close to "now" vTAG reads and the model is calculated.

Data comes from several sources (telemetry, different rates and links), and some arrives late. If vTAG reads right at the newest point, it can pick up gaps or out-of-range values and pass bad inputs to the model. Each option below is a different way to stay a little behind "now" so the data is complete when it's read.

| Option | Default | Behaviour |
|--------|---------|-----------|
| Coverage Cursor with delay (ms) | 2500 ms | vTAG reads up to the coverage cursor minus the delay you set.<br>Coverage cursor: the latest time where ATLAS has data for all parameters, so everything before it is complete. The coverage cursor is the latest point in live data that ATLAS treats as safe to use: it only moves forward once at least 98% of the data packets (by default) have arrived on every stream it checks, or after a 60-second timeout, so data before it is complete while data after it, up to the leading edge, may still be missing. vTAG uses it so the model only gets complete, trustworthy data instead of data with gaps.<br>Why use it: safest choice. The data is complete but slightly older. |
| Leading Edge with delay (ms) | 5000 ms | vTAG reads up to the leading edge minus the delay you set. Leading edge is the newest timestamp received from any source, even if other parameters haven't caught up yet.<br>Why use it: lower latency (closer to real time). The delay gives slower data time to arrive. If the delay is too small, you risk reading incomplete data. |
| Valid Data Status with timeout (ms) | 10000 ms | Before using a sample, vTAG checks that it is valid (not "out of range", or "missing"). If it isn't valid, vTAG retries until the timeout runs out, then carries on. This protects against brief gaps in the data. The timeout stops vTAG from waiting forever if the data never arrives. This is more for visualisation, ATLAS will show gaps in the data if packets are missing, vTAG should do the same so the visualisation doesn't interpolate. |

#### ADS Coverage Settings

For details of the coverage cursor and its settings, see [Coverage Cursor](../../stream/ads/options.md#coverage-cursor) in the ADS options.

### Historical Mode
In Historical Mode you can:
- Set .ssv file name
- Set calculation period
- Play and stop the model

![vTAG Server Settings tab in Historic Mode](assets/vtag-settings-historic.png)

#### Calc Period
Selects the time span of the historical data to process. Choosing Current Lap or Fastest Lap, for example, excludes the rest of the session. The options are:

- Session
- Current Lap
- Fastest Lap
- All Timed Laps
- Current Timebase

#### Sync Models with First Sample Timestamp
Aligns model execution with the timestamp of the first recorded sample.

!!! tip
    Historical sessions already contain a complete timeline and recorded timestamps, so synchronisation is typically not required. It is normally left disabled.

### General Workflow
1. Choose Live or Historic from the Mode list.
2. Choose your own IP address (the machine running ATLAS) in Own IP.
3. In Historic Mode, set Type Identifier to the identifier used to distinguish the vTAG output, for example `VTS` in `xxx.VTS.001.ssv`.
4. Set the options described in the Live Mode or Historical Mode sections above.
5. Start the model. Channel latency (up to 4s) is considered.
6. When "Auto reload historic run" is enabled, the .ssv file is loaded automatically after generation.

## Status Tab
Displays:
- Logging Status
- Memory Size (MB)
- Memory Used (MB)
- Parameter List – parameters created by vTAGServer

### Possible Logging States
- Cleared
- Cleared to Logging
- Stopped
- Logger Only
- Telemetry Only
- End of Logging Pending
- Download Request
- Download Pending
- Download
- Full Reset Request
- Erase
- Disabled
- Reconfiguration Request
- Reconfiguration

## Reset Tab
- **Reset virtual ECU** – reinitialises applications, BIOS, and logging memory.
- **Clear vECU** – removes PGVs and logging configuration. Use whenever programming a new PGV via System Monitor.

## APP Info Tab
Shows:
- Models running per APP
- BIOS usage
- Parameters and PGVs used

## Log Tab
Displays the log, also saved as a standard log file.
### Options:
- **Autoscroll** – disable to stop auto‑scroll
- **Filter out trace** – filters debug information

## Control Section

### Live Mode
- Start/Stop the model

### Historical Mode
- Play/Stop the model
- Progress bar shows processing progress
- Progress may pause temporarily while searching for PGVs

### Process States
- Stop
- Stopped on Error
- Running Live
- Running after Upload
- Running Historical

!!! tip
    - The Process States and the progress are shown in the 'control' part.
    - When running live, no progress is shown. When running on Wire Link Upload or Historical, you can see the progress.
    - Note that in Historical mode the progress bar sometimes 'holds'  for a few seconds. vTAGServer is then searching for the PGV's (this will be shown in the Status Bar of ATLAS Viewer)

### Custom Messages

Application custom messages are supported using the message ID `1XAF 0000 0000 ......`, where the message can be any length and the `X` identifies the application destination. App number zero is reserved for the BIOS.

Custom messages for the BIOS are forwarded on to ATLAS through `vTAG_Client.dll`. The following messages can be used:

| Message     | Response         | Function                                                |
|-------------|------------------|---------------------------------------------------------|
| `10AF 0000` | `07F0 00AF`      | Start processing                                        |
| `10AF 0001` | `07F0 00AF`      | Stop processing                                         |
| `10AF 0002` | `07F0 00AF xxxx` | Rerun process percentage, where `xxxx` is the percentage in hex |
| `10AF 0003` | `07F0 00AF`      | Reset                                                   |
