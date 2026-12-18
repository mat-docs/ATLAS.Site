---
date:
  created: 2026-12-18
categories:
  - Releases
tags:
  - ADS
---
# ATLAS Data Server Release: v9.87.9.5

This release fixes missing high-rate parameters in Multi-Session Offload, several ADS crashes, and a range of SSN2, SQL Race and Dual Recorder issues. It also adds online help, keeps the logged Time of Recording on offloaded sessions, and updates ADS to use Bridge Service v2.1.6.48.

<!-- more -->

## Download

[ATLAS Data Server Installer](https://portal.mclarenapplied.com/portal/Downloads/Standalone%20ADS/ADS%209.87.9.5/AtlasDataServer.exe)

## New Features

### Updated Bridge Service
ADS now uses [Bridge Service v2.1.6.48](https://docs.atlas.motionapplied.com/blog/2026/12/09/bridge-service-release-v21648/).

### Online Help
The Help button, F1 and the Help menu now open the online documentation. The previous offline help is still available from **Help > View Legacy Help**.

### Logged Time of Recording Kept on Offloaded Sessions
Offloaded sessions now keep the Time of Recording logged on the unit. The session identifier, session details, file names and folder date wildcards use the logged time rather than the time of the offload. Dual Recorder copies of offloaded sessions behave the same way.

## Bug Fixes

### Multi-Session Offload Missing High-Rate Parameters
Fixed an issue where a Multi-Session Offload to SSN could produce parameters with no samples at 100 Hz and above. 

### Crash Exiting During Multi-Session Offload
Fixed a crash that could occur when exiting ADS just as a Multi-Session Offload started its next offload.

### Crash Stopping a Recorder After Its Session Had Closed (#61437)
Fixed a crash that could occur when a recorder was stopped again after its Advanced Data Feed session had already closed, for example after Ethernet telemetry failed to start.

### DST Recorder Repeatedly Aborting and Restarting (#61437)
Fixed an issue where a DST recorder could repeatedly abort and restart, leaving orphaned sessions, when RF telemetry was live but the umbilical was disconnected.

### Possible Crash Loading a Session Configuration (#61272)
Added a safeguard against a rare crash that could occur while loading a session configuration.

### Dual Recorder SSN2 Empty After RDR Playback (#60445)
Fixed an issue where the Dual Recorder SSN2 produced from an RDR playback by a Remote Data Server (RDS) slave was an empty session. It now contains the played-back data. Playback with the Dual Recorder enabled runs at the Dual Recorder's pace, so it can take longer.

### Parameters With No Values in SSN2 and SQL Race (#60878, #60951)
Fixed an issue where row-channel data could be lost at message boundaries when recording to SQL Race, leaving some parameters with no values.

### Lap Lists Different Between SSN and SSN2 (#60895, #60938)
Fixed an issue where the SSN2 lap list could differ from SSN when the configuration loaded slowly, including Out Lap handling and laps shorter than the minimum lap time.

### Extra Short Lap at the End of SSN2 Sessions (#60528)
Fixed an issue where SSN2 added an extra lap of about 1.3 seconds before the end of the session. The last lap now matches the SSN In Lap, although the In Lap can be around 35 ms longer than in SSN.

### Dual Recorder Failing to Initialise During Slow Start-Up (#61027)
Fixed an issue where the Dual Recorder could fail to initialise, or exit, when ADS started slowly. The launch is now retried.

### Dual Recorder and a Missing Configuration
Fixed an issue where the Dual Recorder did not wait for a missing configuration. It now keeps waiting and picks the configuration up if it is restored during the recording, so the SSN2 is finalised and saved to the correct destination.

### Dual Recorder Session Name When Linked to an RDS Recorder
Fixed an issue where a Dual Recorder linked to an RDS recorder could export its SSN2 with the name "Acquiring" instead of the session name.

### Offload Slowing Down Over Repeated Runs
Fixed an issue where offload and post-run processing became progressively slower over repeated runs, particularly with multi-unit setups.

### Generic Recorder Not Always Starting With a DST Recorder
Fixed an issue where a Generic Recorder, for example for a vTAG2 data source, could intermittently fail to start automatically alongside a DST recorder.

### Wildcards in SSN2 and SQL Race Names and Folders
Fixed several issues where wildcards were not resolved in SSN2 and SQL Race recordings:

- `%o`, `%O` and dates now resolve in recording folders, export folders and logging-configuration session identifiers.
- Session identifiers and details now resolve `$SESSIONDETAIL_x$` references, parameter names, `$param{fmt}$` format overrides and tokens containing spaces.

SSN2 and SQL Race names now use a two-digit year, the same as SSN.

### RAW Files When Recording to SQL Race (#61361)
Fixed an issue where RAW files could be created in the wrong location, or with unresolved wildcard names, when recording to SQL Race. This applies with or without a Raw Data Root Folder, and with multiple recorders such as an RDS recorder. RAW files from SSN2 and SQL Race recordings also now use the same file extension as SSN, so they can be replayed in ADS.

### SSN2 Offload Folder Path Handling
Fixed an issue where SSN2 or SQL Race offloads could be written to the default location when the configured folder contained leading or trailing spaces.

### Large RDS Log Files
"Opening new RDR file" messages are now only logged at the maximum RDS logging level, which prevents very large log files.

## Known Issues

### Recorder Stops Immediately When the Identifier Contains Run1&lt;recordername&gt;
A recorder can stop immediately and be left in an indeterminate state when its session identifier contains `Run1<recordername>`. 

### %o Short Name Not Resolving for a DST MultiSrc Recorder
The `%o` short data source name can stay resolved for a DST MultiSrc recorder. 

### ADS Crash on Exit While the Bridge Service Has Messages to Send
ADS can crash on exit if it is closed while the Bridge Service still has messages to send.

## Support
If you have any questions about this release or need assistance with upgrading or validation, please contact Support via [Portal](https://portal.motionapplied.com/Tickets/New).
