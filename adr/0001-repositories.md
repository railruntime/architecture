# ADR 0001 — Repository boundaries

Status — Proposed for founder review

## Context

Independent devices need a shared contract. The workspace already contains architecture, branding and .github with their own histories.

## Options

A monorepo simplifies coordinated edits but couples unrelated releases. Folding architecture and artwork into the umbrella reduces repository count but moves existing responsibilities.

## Proposed decision

Keep those three repositories. Add railruntime for project orientation, protocol for shared messages, decoder, throttle, hub and rfid for device firmware, hardware for physical designs and measurements, server for the optional local application and docs for user guides. Keep the workspace root outside version control.

Architecture owns the detailed roadmap, system constraints and decision records. Protocol owns versioned wire definitions and compatibility examples. Keep the dashboard and economy together with the server until independent deployment has a demonstrated benefit.

## Consequences and validation

Changes spanning repositories require linked reviews. Walk a stop request from throttle to decoder and an observation from reader to registry. Check that each interface has one owner and each consumer has compatibility tests planned. Revisit boundaries if releases require recurring lockstep edits.
