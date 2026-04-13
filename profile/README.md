<div align="center">

# Lab Over Wire

**Systems-level MQTT and IoT infrastructure, built in Rust.**

Canada &nbsp;|&nbsp; [laboverwire.ca](https://laboverwire.ca) &nbsp;|&nbsp; contact@laboverwire.ca

</div>

---

We build high-performance messaging and data infrastructure for IoT, embedded systems, and real-time applications. Everything is written in Rust — from bare-metal microcontrollers to browsers via WebAssembly.

## Projects

### [mqtt5](https://github.com/LabOverWire/mqtt-lib) — MQTT v5.0 Platform

A production-ready MQTT v5.0 implementation spanning the full stack:

- **`mqtt5-protocol`** — `no_std` core for embedded targets (ARM Cortex-M, RISC-V, ESP32)
- **`mqtt5`** — Native async client and broker with TCP, TLS, WebSocket, and QUIC transports
- **`mqtt5-wasm`** — Full client and broker running in the browser via WebAssembly
- **`mqtt5-conformance`** — 183 automated tests covering 247 OASIS normative statements
- **`mqttv5-cli`** — CLI for pub/sub, benchmarking, broker management, and credential tooling

Authentication (Password, SCRAM-SHA-256, JWT, Federated JWT), RBAC, broker bridging, OpenTelemetry tracing, QUIC multistream with connection migration, and cloud compatibility (AWS IoT Core, Azure IoT Hub).

```sh
cargo install mqttv5-cli
```

[![crates.io](https://img.shields.io/crates/v/mqtt5)](https://crates.io/crates/mqtt5)
[![docs.rs](https://img.shields.io/docsrs/mqtt5)](https://docs.rs/mqtt5)
[![license](https://img.shields.io/crates/l/mqtt5)](https://github.com/LabOverWire/mqtt-lib)

---

### [MQDB](https://github.com/LabOverWire/MQDB) — Message-Oriented Reactive Database

A reactive JSON document database with a native embedded MQTT 5.0 broker. Every write produces a real-time MQTT event.

- **Agent** (open-source, AGPL-3.0) — Single-node with full database, auth, vault encryption, and consumer groups
- **Native** (commercial) — Distributed clustering with Raft consensus, QUIC transport, and RF=2 replication

Schema validation (JSON Schema draft 2020-12), foreign keys with cascade policies, secondary indexes, TTL expiration, outbox pattern with dead letter queue, consumer groups (broadcast, load-balanced, ordered), and field-level AES-256-GCM encryption via vault. Formally verified with TLA+ specifications.

[![crates.io](https://img.shields.io/crates/v/mqdb-agent)](https://crates.io/crates/mqdb-agent)

---

### [LabOverWire UI](https://github.com/LabOverWire/laboverwire-ui) — Visual MQTT Topology Designer

A browser-based tool for designing, simulating, and generating MQTT topologies:

- Drag-and-drop topology editor built with React Flow
- Live in-browser simulation powered by `mqtt5-wasm` — no backend needed
- Rust client code generation with TLS/mTLS and SCRAM-SHA-256 auth
- Auth diagram editor that exports `passwd.txt`, `acl.txt`, and `scram.txt`
- AsyncAPI 3.0.0 spec and Mermaid diagram export
- Topology validation: bridge loops, unreachable topics, QoS mismatches

Built with React 19, TypeScript, Vite, Tailwind CSS, and Zustand.

---

### [bebytes](https://crates.io/crates/bebytes) — Binary Serialization Derive Macro

A proc macro for zero-fuss serialization of network structs to and from big-endian bytes, with sub-byte bitfield support.

- Derive `BeBytes` on any struct for automatic `to_be_bytes` / `try_from_be_bytes`
- Bitfield attributes (`#[U3]`, `#[U5]`) for bit-level packing
- `no_std` and WebAssembly compatible

```rust
#[derive(BeBytes)]
struct Header {
    #[U4]
    version: u8,
    #[U4]
    header_length: u8,
    total_length: u16,
}
```

[![crates.io](https://img.shields.io/crates/v/bebytes)](https://crates.io/crates/bebytes)
[![docs.rs](https://img.shields.io/docsrs/bebytes)](https://docs.rs/bebytes)

---

### [tla-rs](https://github.com/fabracht/tla-rs) — TLA+ Model Checker

A lightweight TLA+ model checker written in Rust, used internally to verify MQDB's distributed protocols.

- Exhaustive state space exploration with invariant and liveness checking
- Interactive TUI for stepping through states and evaluating expressions
- Compiles to WebAssembly for browser-based model checking
- DOT graph export for state space visualization

[![crates.io](https://img.shields.io/crates/v/tla-checker)](https://crates.io/crates/tla-checker)

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Core | Rust, `no_std`, `async`/`await` |
| Protocols | MQTT 5.0, QUIC, TLS 1.3, WebSocket |
| Platforms | Linux, macOS, Windows, WebAssembly, ARM Cortex-M, RISC-V, ESP32 |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Verification | TLA+, property-based testing, mutation testing |

## Research

Our MQTT-over-QUIC stream mapping research has been published in *Computer Networks* (Elsevier, 2026). Experiment data and reproduction scripts are available in the [mqtt-lib publications directory](https://github.com/LabOverWire/mqtt-lib/tree/main/publications).
