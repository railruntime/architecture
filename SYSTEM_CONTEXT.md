# RailRuntime system context

**Proposed design for model railroads.** No equipment compatibility, operating limits or safety behavior has been demonstrated.

## First workflow — Local roster

An operator opens the local application in a browser, creates a railroad and adds equipment. The server stores the roster locally. A road number is a display value. Each record keeps its own stable ID even if the operator changes a number or assigns a tag later.

A manual location entry records where the operator placed a car. Preserve its source and time separately from a reader sighting or an inferred position. Recording a move must never issue a physical movement command.

The layout throttle can open from a freight assignment and display switching steps. Each virtual locomotive uses its own settings. The route uses mean simulated speed and remains in motion until the last unit stops. Driving does not record a move. The layout cab and decoder bench have independent ownership.

The desktop bench rehearses browser and handheld control with simulated peers. Browser groups coordinate independent grants. A stop can reach only some members. Each decoder retains local supervision. [Offline history](adr/0004-offline-history.md) never grants control. The remaining sections describe physical design possibilities.

## Standalone locomotive control

A handheld throttle requests a target speed and direction from an onboard decoder. The decoder owns motor output and checks local faults, command freshness and authority. Direct wireless operation is the first scenario to evaluate. ESP-NOW is a candidate transport. No mesh routing, hub, server or cloud service is assumed.

| Scenario | Required behavior to test |
|---|---|
| Startup or brownout | Inhibit motion until explicitly authorized. Discard prior speed. |
| Stale, duplicate or conflicting request | Reject stale or unauthorized movement and prevent repeated effects. |
| Lost control link | Decoder enters a defined safe state locally. Measure loss detection and stopping behavior. |
| Emergency stop | Prioritize local stopping over motion requests. Evaluate an independent hardware track-power cutoff. |
| Reconnection or reset | Keep motion inhibited until fresh authorization and a new command. |

The watchdog interval, stopping profile, stop scope and authority transfer remain open. Characterize vintage Lionel field and armature wiring, current and heating before selecting a driver. Evaluate AC peaks, transients, protection and logic resets separately. All circuits and voltage targets are experimental.

## Equipment identity

A checkpoint reports a tag, reader and observation time. A registry maps replaceable tags to stable equipment IDs. For example, a read at the yard entrance records where a hopper was seen. It cannot prove the entire train cleared the previous block. Preserve the observation separately from an inferred location. Missing, stale or conflicting evidence can leave location unknown. Use independent occupancy evidence for clearance.

## Managed layout

```text
Operator dashboard ↔ local server and gateway ↔ hub ↔ turnout, signal and occupancy devices
                                               ↕
                                     embedded control network
```

The hub coordinates local restrictions and reports actual feedback separately from requested state. Server loss must inhibit operations requiring server supervision. Embedded stopping remains available. A return to standalone operation requires explicit authority transfer. Exact routing and arbitration remain undecided.

The server stores equipment history and a graph of blocks, junctions and routes using logical IDs independent of wiring. Unknown occupancy or unconfirmed turnout position must prevent conflicting automatic grants. Reconcile live feedback after restart before trusting stored state.

## Operations and integration

Run the registry, dispatcher, dashboard and economy as modules in one optional local application initially. Simulated time can pause while real watchdogs continue. A freight order creates an assignment. Physical movement still requires local authorization. Require operator confirmation when arrival evidence is ambiguous.

Exercise failure cases in simulation and isolated fixtures before layout trials. Publish results with the hardware revision, protocol version, test conditions and limitations.
