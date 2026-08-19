# Nomad integration contract for Chromium

This repository is the Chromium-specific adapter layer for the Nomad research architecture.

## Hard boundary

Privacy-critical policy must live outside Chromium in the shared Nomad modules, primarily:

- `Nomad-browser`
- `nomad-selection-firewall`
- `nomad-local-reconstruction`
- `nomad-semantic-basins`
- `nomad-constant-rate-fabric`

Chromium-specific code should translate browser events into the shared core and present verified reconstructed resources back to Blink. It must not implement a second independent selection or traffic-shaping policy.

## Integration goals

1. Introduce a Nomad URLLoader/network backend for an isolated Nomad browsing context.
2. Prevent direct DNS/TCP/UDP/WebRTC escape paths from that context.
3. Deliver only already-reconstructed and cryptographically verified resources to Blink.
4. Preserve the Selection Firewall invariant: local search, reading and reconstruction state must not change externally observable emission planning.
5. Audit storage partitions, service workers, preconnect, speculative loading, Safe Browsing requests, telemetry, extensions and crash reporting for identity/content side channels.

## Initial patch order

1. Identify the Network Service / URLLoaderFactory interception boundary.
2. Build a no-network deterministic test backend.
3. Add a bridge to the shared Nomad browser core.
4. Add browser tests proving a Nomad context cannot make ordinary DNS/TCP/WebRTC requests.
5. Only then connect the bridge to the Nomad testnet.

## Security status

No claim of production anonymity is made by this repository. Browser integration is part of the protocol security boundary and requires independent review before deployment.
