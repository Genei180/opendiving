# Evaluate cross-client code reuse

- **Status:** proposed
- **Date:** 2026-11-21
- **Scope:** product + web/PWA + Android + iOS

## Context

OpenDiving has a web/PWA client and a native SwiftUI iOS client. Building an
Android client independently could leave three clients to evolve, test and
release separately. That cost alone does not establish that a shared platform,
runtime, codebase or user interface is the right answer.

The iOS client provides offline-capable logbook work and direct Bluetooth
acquisition for supported dive computers. A shared-client direction must retain
those useful capabilities without making full offline-first operation a product
requirement. [Discussion #112](https://github.com/opendiving/opendiving/discussions/112)
identified Android as the next client need and is the initial context for this
proposal.

## Proposed evaluation

Evaluate whether a named user journey can reuse code across web/PWA, Android
and iOS with lower long-term complexity than client-specific evolution. This ADR
does not select a shared client platform, runtime, framework, migration or
common user interface.

**Expo** and **Tauri** are initial candidate experiments, not a required or
exclusive shortlist. The evaluation may add or remove candidates when the
evidence warrants it.

The goal is to identify behavior worth reusing while keeping local storage and
direct device integration appropriate to each platform. The established service
remains authoritative for authentication, authorization, validation, durable
data, import/export and retained original files.

```mermaid
flowchart LR
    Existing[Existing Web/PWA interface]

    subgraph Client[Candidate reusable code: web/PWA, Android and iOS]
        App[Candidate shared application code]
        Offline[Local offline data]
        Hardware[Optional native hardware integration]
        App --> Offline
        App -.-> Hardware
    end

    Service[OpenDiving service]

    Existing -.->|candidate may reuse parts| App
    App --> Service
```

### Candidate trade-offs to test

**Tauri** can render the existing web/PWA interface in a device shell and may
avoid rebuilding the same mobile screens. It still needs mobile packaging,
WebView/plugin boundaries, native hardware adapters and platform-specific
testing.

**Expo** uses native rendering and can share JavaScript application/domain code
and native-module contracts. It does not reuse the existing web/PWA interface
as the mobile UI, so equivalent mobile screens must be implemented and kept
aligned.

For both options, local storage, background/lifecycle behavior, credential
storage, permissions, Bluetooth/USB, device SDK bindings and hardware testing
remain platform-specific concerns.

### Device-access hypothesis

Direct dive-computer access depends on platform permissions, device libraries
and transports such as Bluetooth or USB. Expo or Tauri must not make those
choices part of the service or force every client to support every device.

An experiment may test whether reusable application code can depend on a
transport-neutral acquisition contract. A capable client adapter would implement
that contract and report the acquisition outcome, original artifact, device
identity/capabilities, cancellation and recoverable failures. It would then hand
the original data to the existing import boundary. The service continues to own
validation, import, durable storage and later access to the resulting logbook
data.

This would let a candidate use platform-appropriate Bluetooth, USB or future
transports without changing the original-file and portability guarantees. A
client without direct hardware support would not implement the adapter; device
support may therefore differ by platform.

## Evaluation

Build small, reversible slices for the selected candidates. The first slices
should, where applicable:

- sign in and use the existing service contract;
- read and edit a dive while temporarily offline, then reconcile it;
- assess one supported dive-computer import or acquisition path through a
  native adapter, including cancellation and a recoverable failure; and
- preserve the original-file lifecycle.

These exploratory prototypes gather evidence only. Before progressing beyond
them, derive the formal comparison criteria and their priorities from the
quality goals collaboratively agreed for the product. Do not treat a framework,
prototype or one successful slice as a selection outcome before that agreement.

Compare the evidence with continued client-specific evolution. Choose a future
direction only in a follow-up ADR that records the evidence, migration and
rollback approach. Retain independently evolved clients if no candidate reduces
long-term complexity without losing current offline or device-acquisition
capabilities.

### Tauri prototype

The companion `opendiving-web` branch
`adr/evaluate-cross-client-code-reuse` contains the first
desktop-development Tauri prototype. It opens the existing Next.js interface in
a development WebView and adds a typed native acquisition command. The initial
adapter accepts a selected original export file, returns its bytes and metadata
through the command boundary, and sends the result through the existing import
flow.

This is work in progress and evidence for this proposed ADR, not a completed
client-platform implementation or framework selection. It currently supplies a
desktop development prototype only; it does not provide Android or iOS clients.
Making either mobile target usable is a later step after the desktop slice has
been evaluated, including platform initialization, device-reachable development
servers, platform-specific integration and the required mobile frontend/API
topology.

This prototype is evidence under test that the existing interface can meet a
candidate acquisition boundary at a Tauri command. It does **not** establish a
transport-neutral acquisition contract or demonstrate Bluetooth or USB
acquisition: the iOS adapter depends on Swift, CoreBluetooth and `libdc-swift`,
so its implementation cannot be copied into Tauri's Rust process. A future Rust
adapter would need to preserve the same original-artifact and outcome behavior
if that contract is adopted. The current Next.js application also uses server
features, so a packaged Tauri client still needs a static/mobile frontend build
and direct API topology before it can replace the deployed web server; Android
or iOS development additionally needs Tauri platform initialization and a
device-reachable development server.

## Consequences

- The project can assess code reuse from evidence rather than a framework
  assumption.
- Native hardware capability remains explicitly platform-specific.
- An experiment may demonstrate a reusable device-adapter outcome contract
  without imposing one device library, transport, runtime or supported-device
  list.
- A follow-up ADR is required before selecting an option or starting a
  migration.

## Links

- [arc42 deployment view](../../07-deployment-view.md)
- [arc42 quality requirements](../../10-quality-requirements.md)
- [Define shared boundaries before selecting client technology](define-shared-boundaries-before-selecting-client-technology.md)
- [Keep the server authoritative while clients may work offline](../interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md)
- [Keep direct device integration client-specific](../product-architecture/keep-direct-device-integration-client-specific.md)
- [Preserve portability and independent instances](../interoperability-and-data/preserve-portability-and-independent-instances.md)
- [iOS client README](https://github.com/opendiving/opendiving-ios/blob/main/README.md)
