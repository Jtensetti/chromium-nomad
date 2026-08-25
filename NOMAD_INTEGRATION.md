# Nomad integration notes for Chromium

**Status: documentation only. No Chromium Network Service, Blink or browser-process code has been modified for Nomad yet.**

This fork is reserved for Chromium-specific integration work once the shared Nomad client and testnet have transport behavior worth integrating.

## Responsibility boundary

Privacy-sensitive policy should stay in the shared Nomad components rather than being reimplemented inside Chromium. The Chromium-specific layer should eventually do two things only:

1. translate navigation/resource requests into the shared Nomad client API;
2. deliver already reconstructed and verified resources back to Blink.

The shared components currently include `Nomad-browser`, `nomad-selection-firewall`, `nomad-local-reconstruction`, `nomad-semantic-basins` and `nomad-constant-rate-fabric`.

## Work that must be demonstrated before this fork is useful

- identify the Network Service / `URLLoaderFactory` interception boundary;
- build a deterministic no-network backend first;
- establish browser tests showing that a Nomad browsing context cannot fall through to ordinary DNS/TCP/UDP/WebRTC paths;
- audit preconnect, speculative loading, Safe Browsing requests, service workers, storage partitions, telemetry, crash reporting and extensions for side-channel network activity;
- only then bridge Chromium to the shared Nomad client/testnet.

The phrase “cannot fall through” is a future test requirement, not a property implemented by this commit.

### The audit, as a checked list rather than a paragraph

`tools/nomad/egress-inventory.json` enumerates eighteen network-capable
surfaces in this tree: what each one is, and what the integration owes it. It
answers the first item above — `services/network/url_loader.cc` and the
`URLLoaderFactory` a renderer is handed through `network_context.cc` are the
interception boundary — and turns the fourth into something a person can work
through.

`tools/nomad/verify-egress-inventory.py` checks every anchor still exists in
this checkout. That is deliberately all it checks: it proves nothing about the
browser's behaviour, only that the list still describes this source tree. A
checklist whose anchors have quietly rotted is worse than none, because it reads
as coverage.

Chromium's process split makes the boundary cleaner than Gecko's — a renderer
cannot reach the network except through a mojo pipe to the network service, so
withholding that pipe is a strong control. The entries worth reading first are
the ones it does **not** cover: WebRTC reaches the network without a URLLoader
at all, the component updater is a full download client that polls on a timer
and is not a browsing feature, certificate verification can fetch OCSP and
intermediates, and an extension is an arbitrary network client inside the
process.

## Security status

This fork currently adds no anonymity property. Browser integration is part of the security boundary and requires its own tests and review before any deployment claim.