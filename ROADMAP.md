# RailRuntime roadmap

**Proposed next milestone — compare route decisions during a turnout failure.** Replay the same faults through the standalone hub and Dispatcher before adding physical outputs. Keep locomotive control independent of both. A separate isolated-board trial can start when boards are available.

Keep dates open. Use the [original phase checklist](archive/original-phase-plan.csv) to trace the goals. Its status column is historical. The [server roadmap](https://github.com/railruntime/server/blob/main/ROADMAP.md) and component roadmaps own detailed tasks.

## Progress against the original goals

| Original area | Available to try | Evidence still needed |
| --- | --- | --- |
| 0 · Foundation | Twelve repositories, contribution guidance, [approved licenses](LICENSE_REVIEW.md) and draft branding | Bring the organization profile and newcomer guides up to date. Review branding and distribution before release. |
| 1 · Locomotive control | [Desktop bench](https://github.com/railruntime/protocol/tree/main/reference/bench), decoder and handheld simulations, diagnostic firmware builds, telemetry, handoff and loss scenarios | Demonstrate standalone behavior on isolated boards. Motor characterization, actual stopping and independent cutoff remain open. |
| 2 · Identification | Replaceable tags, simulated passages, [virtual readers](https://github.com/railruntime/rfid) and operator-reviewed consist and movement suggestions | Measure misses, duplicates and metal interference on moving stock. Reader hardware and enrollment are undecided. |
| 3 · Server and hub | Local Go, PostgreSQL and React application, accounts, simulated device registry, browser controls, backup and restore | The [local hub process](https://github.com/railruntime/hub#connect-a-local-process-to-dispatcher) uses temporary pairing. Durable enrollment, replacement and physical supervision remain open. |
| 4 · Layout infrastructure | Geometry, sites, simulation of turnouts, sections, signals, train motion, route locks and release. Dispatcher separates requests, acknowledgements and observed positions. | Compare route decisions across simulators. Test physical feedback and independent protection separately. |
| 5 · Living railroad | Shared or separate economies, capacity-aware manifests, mixed locals, transfers, contracts, session finances and dispatch suggestions | Run a longer session with a human crew. Check whether the plan still works after a car moves unexpectedly. |
| 6 · Distribution | [Local demo](https://github.com/railruntime/server#try-pine-ridge--river), host tests, firmware build jobs and container checks | Verify a disconnected home installation and recovery. Physical designs, conversion guides and a stable release are outstanding. |

## Now — Compare route decisions

The [standalone turnout trace](https://github.com/railruntime/protocol/blob/main/TURNOUT.md) models one turnout, one block and competing routes. The [local peer](https://github.com/railruntime/protocol/blob/main/HUB_PEER.md) sends snapshots to Dispatcher. These interfaces differ. Compare what the operator can do at each step, including which conflicting routes remain excluded.

**Evidence from merged code.** The [two-hub browser rehearsal](https://github.com/railruntime/server/blob/217cdccf17f8f9f8495080d5b1ca65f4327f194d/docs/alpha.md#hub-failure-rehearsal) passed with server `217cdcc` and hub `eb7066b`. Dispatcher waited for point feedback after acknowledgement. Dropping one reply caused that hub to time out while the other continued reporting. The replacement started without the old request. The operating session then completed. The hub’s 12 host tests, server layout peer race tests and 73 protocol reference tests at `618a89e` also passed. These runs cover separate scenarios. A common route-by-route comparison is still open.

**Proposed trial.** Use the [shared trace](https://github.com/railruntime/protocol/blob/main/turnout.jsonl) as a starting point. Keep a small fixture with a main route, a siding and one shared turnout. Record the request, acknowledgement, reported points, block reading, reservation, permitted starts and reason for refusal in both runs. Retain the first disagreement and the smallest sequence that reproduces it.

| Injected condition | Expected operator result |
| --- | --- |
| Acknowledgement only, then points stuck in the opposite position | No start on unverified alignment. A competing route cannot take the reservation. |
| Correct points with an occupied or unknown block | Start remains blocked. An RFID sighting cannot clear the block. |
| Matching points and fresh clear block before interruption | The reserved route can proceed if its other checks pass. The conflicting route stays excluded. |
| Lost supervision, delayed old report and replacement peer | Old observations cannot restore permission. Require explicit release and a fresh lock after interruption. |

Finish when each case has a repeatable result or a documented difference with an owner. Keep this rehearsal local and optional. It does not establish physical stopping, radio reliability or collision protection.

## Next — Follow the available evidence

- **Isolated boards.** Run the [standalone cases](https://github.com/railruntime/protocol/blob/main/STANDALONE.md) with motor outputs disconnected and the server and hub absent. Save both console logs, revisions, reset and revocation results, watchdog response and restart behavior. Keep these records separate from simulated commissioning. Review the [motor record](https://github.com/railruntime/hardware/blob/main/MOTOR_RECORD.md) and [power questions](https://github.com/railruntime/hardware/blob/main/POWER_REVIEW.md) before planning powered trials.
- **Human operations.** The [merged freight work](https://github.com/railruntime/server/pull/13) includes capacity checks, empty car requests, production constraints and operator-reviewed suggestions. Use the [session rehearsal](https://github.com/railruntime/server/blob/main/docs/alpha.md#operating-session-rehearsal) with two people. Change crews, move a planned car, interrupt the server and reconcile recorded positions before resuming. Capture missed instructions and recovery steps before expanding the economy.
- **Field trials and installation.** Measure missed and duplicate RFID reads against known consists. Keep observations separate from occupancy and clearance. Verify a disconnected installation and restore on a clean home host. Update newcomer guides with the tested revisions and remaining limitations.

## Later — Decide after trials

Revisit physical hub supervision, power districts, cutoff, turnout actuation, reader placement and independent occupancy sensing after bench evidence. Defer automated running until authority, loss of supervision and restart behavior have been separately reviewed. Use operating sessions to choose between waybills, timetables, shared economy refinements and additional automation.

No host rehearsal establishes physical compatibility, braking performance or collision prevention. The [system context](SYSTEM_CONTEXT.md) and [decision records](adr/README.md) distinguish proposals from accepted decisions.
