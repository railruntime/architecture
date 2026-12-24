# RailRuntime roadmap

## Now — Run a complete session locally

The working branches support a PostgreSQL roster, physical layout drawings, recorded moves, industry supply and demand, freight jobs and operating sessions. Review the [server checklist](https://github.com/railruntime/server/blob/main/ROADMAP.md) alongside the matching server branch. No boards or cloud account are required.

- Run a carload from a supplier to a customer. Form a powered consist, open the layout throttle from the order, follow the switching steps and record moves separately. Check that a second operator can pick up the work.
- Compare per-unit direction, calibration and braking on the layout and host benches. Review ownership and independent stop behavior with two to four simulated decoders. Try uneven delays and extended runs.
- Interrupt the server during a handheld run. Review [recovered history](adr/0004-offline-history.md) and confirm that a restart never resumes motion. Review retention, conflicts and gaps with operators.
- Rehearse [simulated RFID observations](adr/0005-rfid-observations.md) with unknown tags, repeated reads, delayed files and missed cars.

## Next — Prepare isolated board trials

Rehearse enrollment, replacement and revocation with the [identity model](adr/0003-controller-identity.md). The simulator can disable handheld access locally. Physical peer provisioning and revocation still need design review.

When boards arrive, start with unpowered motor outputs. Compare console identities, firmware reports, storage retention, radio loss, watchdog behavior and restart inhibition. Keep physical evidence separate from simulated commissioning. Resolve the [hardware questions](FOUNDATION.md) before powered trials.

## Later — Extend physical observations and operations

- Evaluate RFID sightings with explicit source, time and uncertainty. A sighting cannot establish continuous occupancy.
- Evaluate optional hub supervision and independent track-power cutoff.
- Use operating-session feedback to prioritize dispatch, interlocking and shared economy improvements.

## How the plan changes

Use each demo to choose the next useful improvement. Keep detailed tasks in the responsible repository. Hardware experiments can proceed independently. These horizons have no release deadlines.
