# API reference

## Core SocketCAN API

The API name is configurable (`sockcan` by default). The following verbs are registered by `sockcan-binding`:

| Verb | Request argument | Purpose |
| --- | --- | --- |
| `check` | None | Check whether a BCM socket can be opened. |
| `subscribe` | `{"canids":[322],"rate":250,"watchdog":1000,"flag":"ALL"}` | Install receive filters and subscribe to the session event. |
| `unsubscribe` | `{"canids":[322]}` | Remove receive filters from the current session. |
| `close` | None | Close the current session and release resources. |

Provide all four fields in the raw subscribe JSON: the current serialized `SubscribeParam` does not declare defaults. `rate` and `watchdog` are expressed in milliseconds in the API usage. The raw parameter accepts `NEW` and `ALL`, but the current receive-filter callback does not use the flag to select filters; do not assume it provides the same policy as the DBC layer.

Raw BCM frame data contains `canid`, `len`, `stamp`, `opcode` and `data` (byte array). Keep the same AFB session for subscribe and unsubscribe operations.

## DBC API

Each generated message exposes a message verb; its signals expose verbs under the message prefix. For example, `MuxTest` and `MuxTest/MuxSignal` in the multiplexing binding.

| Action | Request example | Purpose |
| --- | --- | --- |
| `subscribe` | `{"action":"subscribe","rate":250,"watchdog":5000,"flag":"all"}` | Subscribe to message or signal updates. |
| `unsubscribe` | `{"action":"unsubscribe"}` | Remove the subscription. |
| `read` | `{"action":"read"}` | Return the current cached snapshot. |
| `reset` | `{"action":"reset"}` | Reset local message or signal state. |

Action names and DBC flags are case-insensitive. The initial DBC defaults are rate 500 ms, watchdog 10000 ms and flag `NEW`. Updated data is rate-gated; other statuses are watchdog-gated and emitted only with `ALL`. Effective backend subscription parameters may be shared across listeners.

Message reads return `canid`, `stamp` and `status`. Signal reads return `name`, `stamp`, `status` and the typed `value`. A read does not request a new CAN frame; reset does not send a frame to the bus. Inspect status before consuming a cached value.
