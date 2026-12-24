# ADR 0003 — Device identity and control ownership

**Proposed.** The desktop simulator and server exercise this model. Board firmware still uses a single pairing.

## Context

An operator can drive from a handheld or a browser. An equipment record may outlive its electronics. A browser session can disappear while the decoder still has a live command. A roster assignment, a radio pairing and permission to move therefore have separate lifetimes.

## Options considered

A shared cab hides which controller sent a command. A server-only lease would make disconnected operation depend on server availability. Separate authenticated peers with one local grant let the decoder supervise movement even during an outage.

## Decision

- Give each physical device a durable logical ID independent of its address, name and credentials. Keep enrollment, key rotation and equipment binding separate. Replacing a controller must require explicit authorization.
- Give the handheld and web gateway distinct peer credentials. The gateway represents one browser actor at a time per decoder. The server scopes that actor to a login session, tab, simulator and locomotive. Short display labels confer no permissions.
- Keep the grant local to one decoder incarnation. Only its current owner can drive, operate functions or renew supervision. Either authorized peer may attempt an emergency stop. The local stop and decoder watchdog must work without a gateway.
- Allow one pending requester. The requester can cancel and the owner can decline. Approval requires zero acknowledged demand and standstill. Confirm inhibition before issuing an offer reserved for the requester. Without a pending request the owner may pass to the opposite interface using an open offer. Require a fresh claim at zero in both cases.
- Expire requests and offers locally. Neither extends supervision. Stop, timeout and reboot must invalidate stale authority. Reconnection alone must never resume motion.

## Consequences and scope

The host broker arbitrates browser actors and selects the simulated radio peer. The decoder checks the radio session and enforces its watchdog. The host uses ten-second windows and simulated speed. A dropped wireless stop can leave motion active until local intervention or watchdog expiry. The server restricts an existing web owner to stop after interrupted supervision. Independent handheld control can continue.

The current server identifies each simulator by a fingerprint of its bench key. Rotation requires re-enrollment. The D, T and W labels are synthetic and the radio keys are test fixtures. The layout simulator retains its own authority over virtual trains.

Before extending this model to boards, specify persistent multi-peer enrollment and revocation, gateway trust, simultaneous claim arbitration, independent stop delivery and how to confirm physical standstill. Test delayed frames, power loss and radio interference on actual hardware.
