---
date:
  created: 2026-12-09
categories:
  - Releases
tags:
  - Bridge Service
---

# Bridge Service Release: v2.1.6.48

This release adds a parameter filter for publishing to Kafka, support for distributed processing, and memory and garbage-collection improvements, and fixes bugs affecting dynamic configuration loading, Generic recorder traffic, multiplexed parameter values, and stream selection.

<!-- more -->

## Downloads

- **Docker:** [Container image](https://hub.docker.com/repository/docker/atlasplatformdocker/bridge-service-host/general)
- **Windows Binary:** [Download](https://portal.motionapplied.com/portal/Downloads/ATLAS%20Streaming%20Platform%20-%20Bridge%20Service/Bridge%20Service%202.1.6.48/MA.DataPlatforms.Bridge.Host.zip)

## New Features

### Parameter Filter for Kafka Publishing

You can now supply a list of parameters in the Bridge configuration so that only those parameters are published to Kafka. All other parameters are dropped before publishing, reducing the volume of data sent to the broker when you only need a subset.

### Distributed Processing Support

The Bridge Service can now take part in distributed processing, so that several Bridge instances can share the processing of data from the same source rather than each handling all of it.

### Memory and Garbage Collection Improvements

Reduced memory use and garbage collection pressure in the Bridge Service packet path, which helps keep latency steady during long-running, high-rate sessions.

## Bug Fixes

### Configuration Files Not Loaded Dynamically (#60683, #60814, #60858, #61385)

Fixed an issue where, if a configuration file was not available when a session started, the Bridge Service never looked for it again, even after the file was copied into the configured folder. Telemetry was not decoded and nothing was published to Kafka until the Bridge Service was restarted. Configuration files that arrive during a live session are now picked up.

### Generic Recorder Messages Blocking TAG and HSL Data (#61231)

Fixed an issue where telemetry from a Generic recorder written to the same telemetry feed as TAG and HSL data prevented the Bridge Service from decoding any messages, producing repeated decoding errors. Generic recorder messages are now identified and skipped, and TAG and HSL data continues to reach the broker as normal.

### Multiplexed Parameter Values Not Updating

Fixed an issue where some multiplexed parameters showed unchanging values when read through the Stream Recorder or the Stream API, while the same parameters updated correctly in the Data Server Telemetry Recorder.

### Stream Selection Rejected When Auto Is Enabled (#61179)

Fixed an issue where the Bridge Service rejected the `StreamSelectionConfig` section if `Mappings` was not specified, even when `Auto` was set to `true`. With automatic stream selection enabled, explicit mappings are no longer required.

## Support

If you have any questions about this release or need assistance with
migration, please contact the Support via [Portal](https://portal.motionapplied.com/Tickets/New).
