---
date:
  created: 2026-12-09
categories:
  - Releases
tags:
  - Stream API
---

# Stream API Release: v2.1.5.2

This release adds packet metadata position information and fixes an issue where session creation could be blocked permanently at startup.

<!-- more -->

## Downloads

- **GitHub:** [Repository](https://github.com/Software-Products/MA.DataPlatforms.StreamApi)
- **NuGet Package:** [Stream API NuGet](https://github.com/orgs/mat-docs/packages?q=&tab=packages&q=MA.Streaming.)
- **Documentation:** [Read docs](../../../developer-resources/secu4/stream_api/index.md)

## New Features

### Packet Metadata Position Information

Packets now include metadata describing their position in the stream, allowing consumers to track where in the stream a packet came from.

## Bug Fixes

### Session Creation Blocked Permanently at Startup (#60682)

Fixed an issue where the Stream API could wait indefinitely for data format and session information while starting up. If that wait never completed, every later request to create a session queued behind it and none could proceed until the service was restarted. Startup no longer waits indefinitely.

## Support

If you have any questions about this release or need assistance with
migration, please contact the Support via [Portal](https://portal.motionapplied.com/Tickets/New).
