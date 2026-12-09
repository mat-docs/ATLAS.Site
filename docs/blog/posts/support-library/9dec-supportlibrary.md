---
date:
  created: 2026-12-09
categories:
  - Releases
tags:
  - Support Library
---

# Support Library Release: v2.1.6.53

This release adds message metadata and a new live merging strategy, reduces memory use when publishing, and adds buffer diagnostics, and fixes bugs affecting startup, session termination, slow consumers, and stopping when several sessions are running.

<!-- more -->

## Downloads

- **Python FFI (GitHub):** [Repository](https://github.com/Software-Products/MA.DataPlatforms.Streaming.Support.Library)
- **NuGet Package:** [Support Library NuGet](https://github.com/mat-docs/packages/pkgs/nuget/MA.DataPlatforms.Streaming.Support.Lib.Core)
- **Documentation:** [Read docs](https://docs.atlas.motionapplied.com/developer-resources/secu4/support_library/reference_docs/)

## New Features

### Message Metadata and Live Merging

Received packets now carry the metadata of the message they were read from, and readers can start from caller-supplied stream offsets. Session information now includes the session creation and termination times. A new column merge strategy is available for the buffering module, merging a session's packets into values without needing a time window.

### Reduced Memory Use When Publishing

The publisher now shares payload arrays instead of copying them, reducing memory use and garbage collection pressure in high-rate scenarios.

### Buffer Depth Diagnostics

Added diagnostics that report the depth of the internal buffers, making it easier to see when a consumer is falling behind.

## Bug Fixes

### Infinite Wait on Startup (#60682)

Fixed an issue where startup could wait indefinitely for data format information, blocking session creation until the service was restarted. Startup now continues instead of blocking permanently.

### Stream Recorder Slow to Stop With Multiple Sessions

Fixed an issue where the packet reader did not stop promptly when two or more sessions were active, so a Stream Recorder could take 30 seconds or more to stop after recording ended.

### Memory Leak With Slow Consumers

Fixed a memory leak that occurred when a consumer was slower than the rate at which data was produced, causing memory use to grow over extended runtimes.

### Exceptions During Session Termination

Fixed an issue where exceptions were thrown while a session was being terminated.

## Support

If you have any questions about this release or need assistance with
migration, please contact the Support via [Portal](https://portal.motionapplied.com/Tickets/New).
