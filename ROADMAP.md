# RailRuntime roadmap

**Proposed next milestone — prove what happens when a turnout fails to move.** Run one simulated turnout, one independently reported block and two competing routes on a local computer. The test should show when Dispatcher can trust a route and what operators see when feedback disappears.

Keep dates open. Use the [original phase checklist](archive/original-phase-plan.csv) to trace the goals. Its status column is historical. The [server roadmap](https://github.com/railruntime/server/blob/main/ROADMAP.md) and component roadmaps own detailed tasks.

## Progress against the original goals

| Original area | Available to try | Evidence still needed |
| --- | --- | --- |
| 0 · Foundation | Twelve repositories, contribution guidance, [approved licenses](LICENSE_REVIEW.md) and draft branding | Bring the organization profile and newcomer guides up to date. Review branding and distribution before release. |
| 1 · Locomotive control | [Desktop bench](https://github.com/railruntime/protocol/tree/main/reference/bench), decoder and handheld simulations, diagnostic firmware builds, telemetry, handoff and loss scenarios | Demonstrate standalone behavior on isolated boards. Motor characterization, actual stopping and independent cutoff remain open. |
| 2 · Identification | Replaceable tags, simulated passages, [virtual readers](https://github.com/railruntime/rfid) and current consist comparisons | Measure misses, duplicates and metal interference on moving stock. Reader hardware and enrollment are undecided. |
| 3 · Server and hub | Local Go, PostgreSQL and React application, accounts, simulated device registry, browser controls, backup and restore | The [hub](https://github.com/railruntime/hub) is planning-only. Physical device enrollment, feedback and authority transfer remain open. |
| 4 · Layout infrastructure | Geometry, sites, simulation of turnouts, sections, signals, train motion, route locks and release | Distinguish commanded alignment from measured position. Demonstrate recovery with stale or conflicting sensor data. |
| 5 · Living railroad | Shared or separate economies, inventories, recipes, car allocation, switching, transfers, sessions and a two-operator freight rehearsal | Try several orders on one train with a human crew. Check whether a combined manifest would improve pickup, delivery and handoff. |
| 6 · Distribution | [Local demo](https://github.com/railruntime/server#try-pine-ridge--river), host tests, firmware build jobs and container checks | Verify a disconnected home installation and recovery. Physical designs, conversion guides and a stable release are outstanding. |

[Server PR #7](https://github.com/railruntime/server/pull/7) groups the next RFID work for review. It covers track markers, simulated crossings, equipment history, operator-verified movements and consist suggestions. The table describes the baseline before that PR. Keep sightings separate from occupancy, clearance and confirmed locations.

## Now — Rehearse independent feedback

The [layout simulator](https://github.com/railruntime/server/blob/7876e379d51c602f7e43fcc5790dfbf776f57336/internal/layout/blocks.go) applies a requested turnout setting immediately. That works for drawing and running a virtual train. It cannot reproduce a turnout that acknowledges a request while the points stay in the wrong position.

Use the [proposed device boundary](https://github.com/railruntime/server/blob/main/docs/device-boundary.md) for a small, optional simulation. Keep the existing local demo usable without a hub.

1. **Protocol and architecture.** Write shared examples for a request, acknowledgement, position report and block reading. Include stable channel identity, boot session, ordering and freshness. Leave the physical bus, packet encoding and timing values open.
2. **Hub.** Build a host simulator that can acknowledge a change independently of reporting the observed position. Allow a stuck turnout, dropped or reordered feedback, unknown occupancy and a restart. No hardware outputs.
3. **Server.** Use the existing route checks in Dispatcher. Show the requested and reported positions separately and explain what blocks a route. Keep conflicting routes excluded while alignment is pending or uncertain.

| Rehearsal | Expected result |
| --- | --- |
| Request a route and receive only an acknowledgement | Alignment remains unconfirmed. Neither the requested train nor a conflicting train can start. |
| Report a misaligned turnout, an occupied block or unknown occupancy | Display the specific reason and withhold a new grant. An RFID read cannot clear the block. |
| Receive a fresh matching position and a fresh, independent clear block reading | The operator can proceed only if all existing route checks pass. The competing route stays blocked. |
| Lose feedback during a run, then replay an old clear report | Mark affected feedback unknown. Preserve conflict protection and require fresh evidence before release. |
| Restart either side, replace a channel or restore a backup | Reject stale reports, review changed bindings and reconcile current state. Do not replay motion or resume automatically. |

**Exit check.** Repeat these cases without boards, with the economic clock paused and accelerated. Record the event sequence and resulting Dispatcher state. Review the results before choosing a physical transport or assigning the hub control authority. The handheld and decoder must retain independent stopping and communication-loss behavior.

## Next — Follow the available evidence

- **When boards arrive**, prioritize the [standalone tests](https://github.com/railruntime/protocol/blob/main/STANDALONE.md) with motor outputs disconnected and no hub or server required. Capture both consoles, firmware revisions, enrollment and revocation across resets, radio loss, watchdog response and restart inhibition. Keep physical verification separate from simulated commissioning. Review the [motor record](https://github.com/railruntime/hardware/blob/main/MOTOR_RECORD.md) and [power questions](https://github.com/railruntime/hardware/blob/main/POWER_REVIEW.md) before planning powered trials.
- **While waiting**, run [Pine Ridge & River with two operators](https://github.com/railruntime/server/blob/main/docs/alpha.md#operating-session-rehearsal). Try two jobs on one train, change crews and interrupt the server. Check [offline history](adr/0004-offline-history.md), ownership, retained orders and explicit restart. Use the crew's friction points to prioritize a manifest or changes to the operating workspace.
- **For newcomers**, replace planning-only language in the organization profile and project README. Have someone follow the [installation guide](https://github.com/railruntime/server/blob/main/docs/install.md) on a clean home host and restore a backup into a separate database. Record the tested revision and any missing steps in the docs repository.

## Later — Decide after trials

Revisit physical hub supervision, power districts, cutoff, turnout actuation, reader placement and independent occupancy sensing after bench evidence. Defer automated running until authority, loss of supervision and restart behavior have been separately reviewed. Use operating sessions to choose between waybills, timetables, shared economy refinements and additional automation.

No host rehearsal establishes physical compatibility, braking performance or collision prevention. The [system context](SYSTEM_CONTEXT.md) and [decision records](adr/README.md) distinguish proposals from accepted decisions.
