# Architecture presentation

The CAN Rust binding provides a reusable receive-side CAN service for Linux and AFB v4. Applications can subscribe to CAN identifiers directly or use a DBC-specific binding exposing decoded messages and signals.

![CAN Rust binding architecture](images/architecture.svg)

| Component | Responsibility |
| --- | --- |
| `sockcan-binding` (`libafb_sockcan.so`) | AFB API, BCM socket lifecycle, receive filters and event delivery. |
| `sockcan-data` | Shared Rust data types and AFB data converters. |
| `dbcapi` | Message and signal verbs, subscriptions and decoded events. |
| `canbus-core-rs` (`lib_sockcan`) | SocketCAN operations and CAN/DBC abstractions. |
| `canforge-rs` (`dbcparser`) | Build-time generation of Rust code from DBC files. |
| `afb-librust` (`afbv4`) | Rust interface to the AFB v4 framework. |

## Runtime data flow

A subscription installs BCM receive filters for the requested CAN identifiers. The core binding associates a BCM socket and event with the AFB session and registers the socket file descriptor in the AFB event loop. Incoming BCM notifications are converted into typed data and forwarded as AFB events. A DBC-specific binding feeds those notifications to its generated message pool and publishes message or signal events to subscribers.

The DBC file is processed at build time, not loaded dynamically by the core binding. The RPM installs the core shared object; application-specific DBC bindings are separate artifacts. The repository includes BMS, Model3 and multiplexing examples, packaged for testing in the redtest subpackage.

The current public verbs provide receive, subscription, diagnostic and local reset operations. They do not expose a CAN frame transmission or signal write verb.
