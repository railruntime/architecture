# ADR 0004 — Recovering offline simulator history

**Proposed for the ecosystem. Implemented on the desktop simulator and server feature branches.**

## Context

A handheld can continue operating without the server. Live polling misses events during an outage. A device may be reassigned before communication resumes. Replaying commands or treating a historical reading as current would be unsafe.

## Options

Server-only polling leaves gaps. Uploading a full event file requires operator intervention and repeated imports. A bounded local journal lets a returning server read incremental batches without coupling control to storage or a network connection.

## Decision under evaluation

The keyed desktop simulator optionally appends events to SQLite in a background thread. The server reads authenticated pages and commits their events and sequence cursor together in PostgreSQL. A device fingerprint, stream ID and sequence identify a record. Acknowledging history never acknowledges a motion command.

Attribute a historical record to a locomotive only when its confirmed settings fingerprint matches the current binding and its time falls between assignment and receipt. Keep conflicts in device history. Report missing sequences. Keep administrative access changes local to the host. The controller type cannot identify a person by itself.

## Consequences

The host retains 4096 entries. A full queue, abrupt shutdown or prolonged outage can leave gaps. Live and historical sources may both describe one fault. Completed motion intervals are diagnostic evidence. They do not schedule maintenance automatically. The server keeps a cursor per device stream even after unpairing.

This implementation assumes local clocks and trusted host storage. A new simulator key requires a separate journal. Embedded storage wear, clock quality, enrollment across key rotation and physical access revocation remain open. Physical gateways, hubs and RFID readers have no journal implementation yet.
