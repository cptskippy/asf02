# asf02

Lulumiao pet slow feeders can only be managed via an App that has since been 
delisted from the Google Play store. Without the App, owners cannot update
feed schedules or synchronize the feeder clock which is prone to drift.  This
library allows you to once again manage your slow feeder and save it from 
the landfill.

Python client library for managing **Lulumiao pet slow feeders** over BLE.
The protocol was reverse-engineered from the vendor Android app and
**verified to work with devices having v1.19.12 firmware**.

The feeder speaks a small JSON-RPC dialect over two GATT characteristics. 
This library wraps the whole conversation — discovery, pairing, unlock, 
schedule management, on-demand feeding, and status — behind a tiny async 
API. Built on [`bleak`](https://github.com/hbldh/bleak); no other runtime 
dependencies.

## Product Details
| | |
|---|---|
| Brand | Lulumiao |
| Device | Pet slow feeder |
| Manufacturer | Hong Kong M Spacer Limited |
| Model | CWH01L-A1 (OEM model `ASF02`, per `info` and BLE advertising) |
| FCC ID | [2A9QN-CWH01L-A1](https://fccid.io/2A9QN-CWH01L-A1) |

## Product Images
![Lulumiao pet slow feeder](slowfeeder.png "Lulumiao pet slow feeder")

## Install

### From a local repo checkout
```bash
pip install -e ".[dev]"  # includes pytest
```

### From GitHub
```bash
pip install git+https://github.com/cptskippy/asf02.git
```

### From PyPI
```bash
pip install asf02
```

## Quick start

```python
import asyncio
from asf02 import ASF02Client

async def main():
    async with ASF02Client("<DEVICE_MAC>", token="<BIND_TOKEN>") as feeder:
        await feeder.unlock()                 # required on every connect
        await feeder.sync_time(-25200)        # PDT w/DST in seconds
        info = await feeder.info()            # {'f': '1.19.12', 'm': 'ASF02', ...}
        status = await feeder.status()        # {'n': 1065, 'b': 458, ...}
        await feeder.feed(1)                  # dispense 1 portion now
        await feeder.set_schedule([(15, 30, 1), (16, 0, 1)])

asyncio.run(main())
```

## Discovery

```python
from asf02 import discover_feeders

async def main():
    for f in await discover_feeders(timeout=10):
        print(f.address, f.model, f.rssi)
```

Feeders advertise continuously: local name `ASF02-<last6 of MAC>` plus
manufacturer data (company `0xFFFF`) starting `02 03`, with the MAC embedded.


## Pairing / tokens

- Generate a token: `ASF02Client.new_token()` (10 chars, same charset as the vendor app).
- Keep the token with your device config. The unlock code is always derived
  from it (`md5("0000:"+token)` — see `unlock_code_for`).
- Store it in the device: `await feeder.bind(token)`. **Re-binding overwrites**
  the previous token — the old one stops working.

## Schedules

- The device stores a **fixed 10-slot array**; `set_schedule` replaces it.
- Entries are `(hour, minute, portion)` or `(hour, minute, portion, enabled)`.
- `set_schedule([])` (or `clear=True`) wipes the schedule.
- **Time fields are hex on the wire** — the library handles this, but know it:
  `0012000200` is 18:00, not 12:00.
- The **write response** confirms what the device stored (a 10-slot array
  echo) — treat it as the authoritative confirmation.

## Behavior notes (learned from the hardware)

- The device **locks across every (re)connect** — call `unlock()` each time
  (or use `connect_unlocked()`). Only `info` works while locked.
- `time.calibration` takes **epoch seconds** + tz offset in **seconds**
  (incl. DST; e.g. −25200 for PDT — same convention the vendor app uses).
  Always re-sync on connect; schedules run on the device clock.
- `feeder.log` works (a 205-byte reply on the tested unit), but on a link
  without the link-layer data-length extension no reply that large ever
  arrives — `get_log()` returns `None` in that case instead of erroring.
- No MTU negotiation is needed for any documented command: the feeder caps
  the ATT MTU at 247 either way (it answers a 517 request with 247), so the
  149-byte plan reply and the 205-byte log reply both fit in a single
  notification. What matters is the link layer: on a radio without the
  data-length extension (e.g. a Pi Zero class built-in, Bluetooth 4.1),
  replies never arrive past ~81 bytes and plan/log reads stay silent; a
  Bluetooth 5.0 USB dongle answers every time.
- Transient connections are fine: connect → work → disconnect. The feeders
  run autonomously between visits.
- The feeder clock drifts over time and freezes entirely while unpowered.
  Sync it (`sync_time()`) semi-regularly — and on every reconnect if you
  want schedules to stay on time — since the schedule runs on the device
  clock, not yours.

## Home Assistant

The library builds its own `bleak.BleakClient` by default. To run inside
Home Assistant the connection must go through HA's managed Bluetooth
stack (connection slots, adapter/ESPHome-proxy routing), so pass a
`client_factory` that returns HA's wrapper instead:

```python
from homeassistant.components import bluetooth

ble_device = bluetooth.async_ble_device_from_address(
    hass, address, connectable=True)
async with ASF02Client(address, token,
                       client_factory=lambda addr: ble_device) as feeder:
    ...
```

The factory may return a pre-constructed client; only its
`connect`/`disconnect`/`start_notify`/`write_gatt_char` methods are used.
Without the argument the library behaves exactly as before (plain bleak),
so standalone use and the CLI example are unaffected.

## API Status

| Method | Status |
|---|---|
| `info` | ✅ Working |
| `bind` | ✅ Working |
| `unlock` | ✅ Working |
| `time.calibration` | ✅ Working |
| `feeder.status` | ✅ Working |
| `feeder.feed` | ✅ Working |
| `feeder.stop` | ✅ Working |
| `feeder.plan` (read) | ✅ Working (see NOTE below) |
| `feeder.plan` (write) | ✅ Working |
| `feeder.log` | ✅ Working (see NOTE below) |

**NOTE:** Earlier versions of this README said the v1.19.12 firmware never
answers `feeder.plan` reads or `feeder.log`. That was wrong: both work on
this firmware when the read is sent the way the vendor app sends it —
`feeder.plan` / `feeder.log` with **no `p` field** — over a link with the
link-layer data-length extension (a Bluetooth 5.0 USB dongle answered every
read in testing). On links without it (e.g. a Pi Zero class built-in radio,
Bluetooth 4.1), replies of 149 bytes or more never arrived, so reads can
stay silent.

## Project layout

```
asf02/
  protocol.py    pure codecs + constants (unit-testable, no I/O)
  client.py      async device client (bleak)
  discovery.py   scanner
examples/cli.py  demo CLI (run on a machine with Bluetooth)
tests/           unit tests anchored to real captured wire traffic
```

## Publishing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how releases are cut and how
PyPI publishing is configured.

## License

Apache-2.0
