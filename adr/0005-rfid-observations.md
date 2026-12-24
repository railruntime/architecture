# 0005 — RFID checkpoint observations

**Status** Proposed

## Context

Passive tags can be replaced. Steel track, speed and mounting can cause missed reads. A stationary car may generate many reads. A simulated file can also be delayed, altered or imported twice.

## Options

Directly moving equipment from a tag read would let ambiguous evidence change freight, consist and dispatch records. Using the tag as the roster key would lose continuity on replacement. An independent observation log allows later comparison while keeping current operations authoritative.

## Proposal

- Start with a manually grouped [simulated passage](https://github.com/railruntime/protocol/blob/main/RFID.md). The RFID project generates files offline. The server checks the reader and checkpoint pair, retains raw order and groups repeats for display. Every new window has its own ID.
- Link each checkpoint to a logical location. Keep the drawing independent. The first registry uses railroad-wide IDs and one fixed reader per checkpoint.
- Keep the equipment UUID stable. Record tag assignments as half-open intervals from assignment until replacement or removal. Resolve each read at observation time. Retain unknown reads and snapshot matches, labels, location, receipt time and importing account.
- Allow operators and administrators to submit simulated evidence. Only administrators change the registry. A reader name in a file is a claim by the importer. It grants no device or throttle authority.

## Consequences

A window cannot prove train completeness, coupling, direction, continuous occupancy or clearance. Observation imports have no effect on equipment positions, switching, economy, control or emergency stopping. Any future reconciliation should require independent review.

Rehearsals assume aligned clocks. Retention, physical reader authentication, offline time quality, reader replacement and automatic grouping remain open. Measure misses and duplicates on representative steel track before choosing hardware or thresholds.
