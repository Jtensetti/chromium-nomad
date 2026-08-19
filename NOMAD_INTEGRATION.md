# Nomad integration notes for Chromium

**Status: documentation only. No Chromium Network Service, Blink or browser-process code has been modified for Nomad yet.**

The shared v0.1 browser-core contract now exists in `Jtensetti/Nomad-browser` at release-candidate commit `705a3c0b11e2cfc3b7e18e89effd3d4958948176`. It provides:

- an immutable cache that accepts only exactly verified Nomad objects;
- a canonical signed bundle mapping renderer paths and MIME types to object hashes;
- a GET/HEAD adapter with no resolver, socket, HTTP client or network fallback;
- a non-configurable egress policy covering DNS, TCP, UDP, HTTP, WebSocket, WebRTC, speculative loads, service workers, extensions, telemetry, crash reporting and Safe Browsing.

**This Chromium fork does not call or enforce that contract.** The core API being available is not Chromium isolation.

## Chromium responsibility boundary

The Chromium-specific layer must:

1. create a separately identifiable Nomad browser context, process model and storage partition;
2. route top-level and subresource requests through a dedicated `URLLoaderFactory` backed only by the shared verified-local adapter;
3. call the deny policy before scheme dispatch and at every Network Service/socket capability;
4. deliver only adapter-returned, bundle-bound bytes and MIME types to Blink;
5. fail closed—never retry through the default Network Service.

Private query, basin, candidate and reconstruction state must not be passed to the Network Service or public network planner.

## Required implementation checkpoints

- define the BrowserContext, StoragePartition and `URLLoaderFactory` interception points;
- implement a `nomad:` scheme backed only by the shared adapter;
- isolate cookies, cache, history, permissions, credentials and service workers from ordinary profiles;
- disable or gate host resolution, TCP, UDP, QUIC, WebSocket, WebRTC, preconnect, prediction/prefetch, CSP reports, extensions, component updates, telemetry, crash upload and Safe Browsing networking;
- add negative browser tests for top-level loads, subresources, workers, redirects, reports, WebRTC, extensions and background services;
- run packet/DNS capture while those operations are attempted and require zero egress;
- test idle and private-query worlds under the same public Nomad traffic class;
- obtain browser-security review before any deployment claim.

## Completion gate

This fork remains outside the Nomad v0.1 research-reference Definition of Done. It becomes a release candidate only when engine code and packet-level negative tests—not documentation—demonstrate that a Nomad context cannot reach ordinary networking.

## Security status

This fork currently adds no anonymity or endpoint-isolation property.
