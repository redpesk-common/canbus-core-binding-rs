# Multiplexing example

The supplied DBC defines an eight-byte message `MUX_TEST` (CAN ID `0x142`, decimal 322). Its two-bit multiplexer selects the active signals:

| Multiplexer | Page | Signals |
| --- | --- | --- |
| 0 | STATE | `open`, `closed`, `direction`, `mode` |
| 1 | MEASURE | `speed`, `temperature` |
| 2 | INVALID | No page-specific signals defined. |

The speed signal is signed with a scaling factor of 0.1 m/s; temperature is signed in degrees Celsius. Page-specific fields intentionally overlap in the CAN payload.

## Run the example

From the source repository root, install `iproute`, `can-utils` and the build/runtime prerequisites. Create a virtual CAN interface (skip creation if it already exists):

```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
cargo build -p sockcan_binding -p can-multiplexing
export CARGO_TARGET_DIR="$PWD/target"
bash examples/samples/dbc_multiplexing/script/start_binding.sh
```

The sample starts AFB on port 1234 with the `sockbcm` and `can-multiplexing` APIs. In an AFB client using a persistent session, call `sockbcm/check` without arguments, then subscribe to `can-multiplexing/MuxTest/MuxSignal` with `{"action":"subscribe"}`. Subscribe to `MuxTest/Speed` to observe the measurement page.

In another terminal, send a frame for each page:

```bash
cansend vcan0 142#0000000000000000
cansend vcan0 142#0100000000000000
```

The multiplexer values are 0 and 1 respectively; the measurement frame encodes zero speed and temperature. Allow for rate gating and inspect the decoded status and value. Read or unsubscribe using the same verb and the corresponding `action` field.

## Functional tests

The repository includes Python functional tests using `python-can`, `cantools` and AFB test helpers. Install `tests/requirements.txt` in a virtual environment and run `./tests/run.sh --setup_vcan --cleanup_vcan` on a development host. The runner can create and remove the virtual interface; use an isolated test interface to avoid disrupting other users.

`tests/functional/test_can_multiplexing.py` checks multiplexer notifications and page-specific signal behavior. Additional tests cover general CAN binding behavior and memory isolation.
