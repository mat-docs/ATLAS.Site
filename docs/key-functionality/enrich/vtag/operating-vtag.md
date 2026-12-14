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
Only available when "Re-run model on cable data" is enabled. Defines how reprocessed cable data is grouped when generating the vTAG Server session. The options are the same as in Historic Mode: Session, Current Lap, Fastest Lap, All Timed Laps and Current Timebase.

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

The data capture point controls when vTAG Server processes incoming live data.

| Option | Default | Behaviour |
|--------|---------|-----------|
| Coverage Cursor with delay | 2500 ms | Recommended. Prioritises complete and reliable model inputs. |
| Leading Edge with delay | 5000 ms | Lower latency and closer to real-time operation, but with an increased risk of processing incomplete inputs. |
| Valid Data Status with timeout | 10000 ms | Optional validation layer. Retries processing until missing or invalid samples become available, or until the timeout expires. |

!!! info "What is the coverage cursor?"
    The coverage cursor is the time position at which specific user-definable criteria (the Coverage Timeout and Coverage Minimum Percentage settings) have been met.

#### ADS Coverage Settings

![Coverage Cursor settings](assets/vtag-coverage-cursor-settings.png)

| Setting | Default | Description |
|---------|---------|-------------|
| Coverage Minimum Percentage | 98% | The minimum percentage of quads received before the coverage cursor moves to its next position. |
| Coverage Timeout | 60 s | The maximum time allowed for the Coverage Minimum Percentage to be reached. The coverage cursor moves to its next position when the timeout is exceeded. |
| Coverage Cursor Span | 50% | Controls how the coverage cursor is calculated when it is being calculated on an incomplete block, that is, one which is under construction. It is not used when calculating the coverage cursor position on completed blocks of packets. |

### Historical Mode
In Historical Mode you can:
- Set .ssv file name
- Set calculation period
- Play and stop the model

![vTAG Server Settings tab in Historic Mode](assets/vtag-settings-historic.png)

#### Calc Period
Determines how the generated vTAG Server session is organised when processing historical data. The options are:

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
3. In Historic Mode, specify a session name in Type Identifier (part used by extension manager). If omitted, the .ssv file name matches the .ssn file.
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
