# Foundation review

The workspace root holds the original context and development instructions. The [current roadmap](ROADMAP.md) prioritizes the local server. The existing organization, architecture and branding repositories retain their histories. Nine additional repositories were initialized locally.

## Assumptions for review

- Keep the twelve sibling repositories described in [ADR 0001](adr/0001-repositories.md). The nested railruntime directory is the public entry point.
- Start with O-scale three-rail Lionel equipment. Keep other implementations possible through transport-independent contracts.
- Use graphite and signal orange with “Real trains. Living worlds.” as a draft. The earlier teal design remains in Git history.
- Keep the workspace context local. Each repository should explain its purpose independently.

## Open decisions and dependencies

| Topic | Next evidence or decision |
|---|---|
| Licensing | Founder reviews the [license candidates](LICENSE_REVIEW.md) and approves terms by artifact type. |
| Community | Confirm reporting channel, governance and organization permissions. Add a project board if coordination needs grow. |
| Brand | Review logo, domain, trademark clearance and asset terms. |
| Locomotive | Record representative motor measurements before circuit selection. Resolve input limits, protection, keep-alive and safe stopping experimentally. |
| Protocol | Review pairing, authorization, timeout, encoding, compatibility, update strategy and direct versus hub control. |
| Identification | Compare readers and placement on steel track. Select independent occupancy sensing separately. |
| Layout and server | Evaluate hub bus, stack, persistence, topology, dashboard and clock rules against offline scenarios. |
| Release | Define versioning, isolated hardware testing and release evidence before distributing builds. |

There is no blocker to local documentation. Hardware compatibility and safety remain unverified. No license has been selected.


These decisions can proceed alongside local server work. The [original checklist](archive/original-phase-plan.csv) is a historical snapshot. Its ordering and status fields are retired.
