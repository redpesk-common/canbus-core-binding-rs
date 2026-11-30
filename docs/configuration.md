# Installation and configuration

On a redpesk target with the appropriate package repositories enabled:

```bash
sudo dnf install canbus-core-binding-rs
```

The RPM installs `/usr/redpesk/canbus-core-binding-rs/lib/libafb_sockcan.so` (assuming the standard `/usr` prefix). The AFB binder runtime and a configured Linux CAN interface are required.

For development, build from the repository root with `cargo build -p sockcan_binding`. Cargo fetches Git dependencies from `canbus-core-rs` and `afb-librust`. The full workspace also uses the `dbcparser` crate from `canforge-rs`. See the RPM spec for native build dependencies.

## Core binding configuration

Example AFB binder configuration for a virtual CAN interface:

```json
{
  "port": 1234,
  "binding": [{"path": "/usr/redpesk/canbus-core-binding-rs/lib/libafb_sockcan.so"}],
  "set": {
    "libafb_sockcan.so": {
      "uid": "sockbcm",
      "dev": "vcan0",
      "event_uid": "sockbcm",
      "info": "SocketCAN BCM service"
    }
  }
}
```

| Key | Default | Description |
| --- | --- | --- |
| `uid` | `sockcan` | Public API name. |
| `dev` | `vcan0` | SocketCAN interface. |
| `event_uid` | `sockbcm` | Core notification event name. |
| `sock_api` | Value of `uid` | Backend API name in shared configuration. |
| `info` | Empty string | API description. |
| `acls` | `acl:sockcan` | API permission. |

Start the binder with `afb-binder --config=binding-config.json`. Configure permissions for the intended clients and CAN socket access according to the target security policy. Use a controlled test environment before deploying on a physical bus.
