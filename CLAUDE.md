# Pico Temperature — Claude Context

## Project overview

MicroPython firmware for a Raspberry Pi Pico W (or Pico 2 W). Reads DS18B20 1-Wire temperature sensors, an SHT3x I2C temperature + humidity sensor and/or an SCD4x I2C CO2 sensor, and sends the readings as JSON over UDP, by multicast and/or unicast (IPv4 or IPv6). The firmware has no HTTP or cloud output. Forwarding to services such as IoTPlotter, Prometheus or a database is the job of a separate receiver that listens for the packets (the built-in IoTPlotter feed was removed in 2.1.0).

**All reusable code lives in `kdmp`**, the author's own MicroPython package, included as a submodule. It isn't tied to any particular board and targets both the Pico and the ESP32. New reusable code (sensor drivers, logging, networking) goes into `kdmp`.

**History:** the project started on Eugene Tkachenko's `itk_pico` framework, which inspired it and was its starting point. Thanks to Eugene. The author moved everything to `kdmp` so the code can run on more kinds of board and so the author controls the design choices; that's not a criticism of `itk_pico`. From 3.2.0 nothing uses `itk_pico`, and the submodule has been removed.

## Repo layout

```
pico-temperature/
├── main.py              Entry point — no boot.py exists, MicroPython runs main.py directly
├── config.py             Per-device settings, committed with placeholder values
├── kdmp/                 Git submodule — reusable board-agnostic package (see kdmp/CLAUDE.md)
│   ├── log.py            Levelled logger (kdmp.log.get(name), set_level from config.LOG_LEVEL; log.err(e) for error text)
│   ├── net/              wifi.py (WiFi: connect/reconnect with timeout + watchdog feed), udp.py (Multicast, Unicast senders)
│   └── sensors/          base.py (SensorDriver: ids()/read() -> list of readings, quantities), sht3x.py, scd4x.py, ds18b20.py
├── LICENSE               Apache 2.0
└── README.md
```

`kdmp` is a separate git repo, checked out here as a submodule and also as a standalone clone. The private file imported below gives that clone's local path. **When changing anything under `kdmp/`, edit the standalone copy, commit and push it there first, then bump the submodule pointer here** (check out the new kdmp tag in `kdmp/`, then commit the updated gitlink). Editing only the submodule checkout leaves the standalone copy stale and the change unpushed.

## Deployment

There is no build step. Files are copied directly onto the Pico's MicroPython filesystem (see `README.md` Installation section for the exact file list: `main.py`, `config.py`, `kdmp/__init__.py`, `kdmp/log.py`, `kdmp/net/*.py` and `kdmp/sensors/*.py`). Before copying changed code to a unit, **bump `VERSION` in `main.py`** — it's sent in every UDP message specifically so units can be identified by firmware version without physically consoling into them (e.g. via a Prometheus label sourced from the UDP collector).

`config.py` holds **per-device** settings, not code version info: Wi-Fi credentials (`SSID`/`PSK`), `LOG_LEVEL`, `LOG_FILE`/`LOG_FILE_MAX`, sensor buses (`ONEWIRE = {"pin": 15}`, where absent means enabled on `GPIO_PIN` and `None` means off; `SHT3X = {...}` and `SCD4X = {...}`, where absent or `None` means off), per-sensor names/offsets/`rh_offset`/`publish` (`SENSOR` dict, keyed by DS18B20 ROM ID, SHT3x serial or SCD4x serial), and where readings go: `MULTICAST = {"group", "port", "ttl"}` (absent means on, using the older `MCAST_GROUP`/`UDP_PORT`; `None` means off) and `UNICAST` (one `{"host", "port"}` dict or a list of them; absent or `None` means off). Destinations must be IP addresses, never hostnames. Older per-device configs may still contain the removed feed settings (`BASE_URL`, `API_KEY`, `FEED_ID`, `FEED_ENABLED`, `PICO_NAME`). Nothing reads them any more, so they're harmless.

## Architecture / boot flow

No `boot.py` — MicroPython runs `main.py` on power-up directly.

1. `kdmp.log.set_level(config.LOG_LEVEL)` runs first, then `log.set_file()` (`LOG_FILE`: absent means `/log.txt`, `None` means off; `LOG_FILE_MAX` default 8192). After `VERSION`/`FW`, one `record()` boot line goes to the file: firmware, MicroPython, `machine.reset_cause()` name, and board uptime (a large uptime means a soft reset).
2. LED (`Pin("LED", Pin.OUT)`) and hardware watchdog (`WDT(timeout=config.WDT_TIMEOUT_MS)`, or disabled if `WDT_TIMEOUT_MS <= 0`) are initialised.
3. `build_drivers()` creates only the buses that config enables (`kdmp.sensors.ds18b20.DS18B20` on `OneWire(Pin(pin))`, then `kdmp.sensors.sht3x.SHT3x`, then `kdmp.sensors.scd4x.SCD4x`; each in a try/except). The DS18B20 driver doesn't raise when it finds no probes: it searches again every 10th read. I2C objects come from `_get_i2c()`, which keeps one per controller: sensors on the same controller share it, and a second pin pair on a controller in use is an error and that sensor is skipped (re-initialising a controller with other pins silently re-maps it).
4. `resolve()` maps each ID to a name, offsets and a `publish` set from `config.SENSOR`. The name precedence is `SENSOR[id]`, then the driver's fallback `name`, then `SENSOR["default"]`, then `DefaultSensor<n>`. `publish` is `SENSOR[id]["publish"]` if set (unknown names warned and ignored), else `DEFAULT_PUBLISH[model]` in `main.py`, else everything the driver measures (`driver.quantities`); it's always limited to what the sensor measures.
5. `check_locations()`: a `name` is a **location**, not a probe. Each quantity at a location must come from exactly one sensor. A clash is logged as an error naming every sensor involved (both keep sending), and one info line per location shows where each value comes from.
6. `build_senders()` creates a `kdmp.net.udp.Multicast` and/or `Unicast` sender for each enabled destination, the same way `build_drivers()` does for sensors. A bad entry, such as a hostname, is logged as an error and skipped. It logs `Sending to: ...`, or warns if nothing is enabled.
7. Initial Wi-Fi connect loop (`kdmp.net.wifi.WiFi`): `wifi.connect(...)` with a bounded `timeout`, retried every 5s on failure (feeding the watchdog between attempts) — never blocks forever.
8. Main `while True:` loop: feed watchdog → LED on → `wifi.try_reconnect_if_lost(...)` (which also logs IPv6 addresses when they change) → for each driver, feed the watchdog and call `read()` → debug-log every measured quantity, then send one packet per reading to every sender (`type: "reading"`) with only the published quantities, or nothing if none are published → `send_events()` sends whatever the driver queued in `events()` as `type: "event"` packets → LED off → sleep, chunked into ~1s increments (feeding the watchdog each chunk).

## Known gotchas (from a field Wi-Fi-hang investigation)

- Units were getting stuck (LED permanently on, no recovery) after a power outage when the router was slow to come back — traced to an **unbounded** `while not wlan.isconnected(): ...` loop in the old itk_pico `wifi.py`'s `connect()`. Fixed by adding a `timeout` parameter that returns `False` after `config.WIFI_CONNECT_TIMEOUT` seconds instead of looping forever, plus a hardware watchdog as a last-resort backstop. kdmp's `WiFi` keeps both.
- **Never call `wifi.connect()` or `wifi.try_reconnect_if_lost()` without a timeout**, and don't reintroduce an unbounded connect-wait loop.
- The RP2040 hardware watchdog's max timeout is ~8388ms (RP2350 is ~16777ms); `config.WDT_TIMEOUT_MS` must respect whichever chip is in use. Any section that can run longer than that must periodically call `wdt.feed()` — this is why the end-of-loop `sleep(config.SLEEP)` is chunked into 1s increments rather than a single `sleep()` call.
- `wdt` can be `None` (when `config.WDT_TIMEOUT_MS <= 0`) — always guard `wdt.feed()` calls with `if wdt is not None:`.
- The SCD4x NACKs everything if left in a bad state until it's **fully power-cycled**; a soft reset doesn't remove its power.
- The SCD4x can also drop out of measuring and report "no new data" for ever with no error. That was a field failure in December 2026: CO2 stopped for good with nothing logged. Since kdmp 0.5.0 the driver treats ~15 s with no data as a stall and recovers step by step (restart, restart, reinit, power_down). Each step is a warning in the log file and an event packet. Don't hide or drop these events in `main.py`; the receiver alerts on them.
- While the SCD4x is in periodic measurement, only `read_measurement`, `get_data_ready_status`, `stop_periodic_measurement` and the ambient-pressure commands are allowed (see `kdmp/CLAUDE.md`). Its temperature reads a few °C high for a minute or two after (re)start.
- A sender's `send()` never raises: a network error is logged and the main loop carries on.
- IPv6 on MicroPython 1.29 (Pico 2 W): a socket must be bound to `::` before sending, or every send fails with `EINVAL`. kdmp's senders do this. The global IPv6 address arrives a few seconds after Wi-Fi connects.

## UDP message format

JSON over UDP to every enabled destination (`MULTICAST` and/or `UNICAST`), one packet per physical sensor reading, with `type: "reading"` (plus `type: "event"` packets for sensor stalls and recoveries, below). Several packets can share a `name` (a location).

- Each packet carries `model` (`ds18b20`/`ds18s20`/`ds1822`, `sht30`/`sht31`/`sht35`, `scd40`/`scd41`/`scd43`/`scd4x`), `name`, `sensor`, `fw` (`os.uname().release`) and `version` (the `VERSION` constant in `main.py`).
- It carries only the sensor's **published** quantities (`publish`; model defaults in `DEFAULT_PUBLISH`):
  - `temperature` with `offset` applied, plus the `offset` field
  - `humidity` with `rh_offset` applied, plus the `rh_offset` field (added in 2.1.0)
  - `co2` as an int, in ppm (added in 3.0.0)
- Values are rounded to 2 dp **after** the offsets are added.
- A reading with nothing published sends no packet.
- Firmware before 2.1.0 also sent `type: "status"` packets with the IoTPlotter feed result. Those are gone.

Firmware older than 2.0.0 sends `type: "temperature"` with no `model`, `humidity` or `fw`, so receivers must accept both types until every unit is upgraded. Consumers depend on `type`, `name` and `version`, so keep those stable. **From 3.0.0 `temperature` is no longer in every packet** (an SCD4x packet carries only `co2` by default); receivers must skip quantities a packet doesn't contain.

```json
{"type": "reading", "model": "sht30", "name": "LivingRoom", "sensor": "20e80802", "temperature": 22.5, "humidity": 49.9, "offset": -0.5, "rh_offset": 0.0, "fw": "1.24.1", "version": "3.0.0"}
{"type": "reading", "model": "scd41", "name": "LivingRoom", "sensor": "1cab65073b57", "co2": 466, "fw": "1.24.1", "version": "3.0.0"}
```

**Event packets (from 3.3.0):** `type: "event"`, sent to the same destinations whatever `publish` says. Each one is the driver's event dict plus `type`, `name`, `uptime_s`, `fw` and `version`.
- `event` is one of `stall`, `attempt`, `failed`, `recovered`.
- `action` is one of `restart`, `reinit`, `power_down`.
- Other fields: `attempt`, `ok`, `took_ms`, `status`, `since_data_s`, `model`, `sensor`.

The exporter counts them, and Grafana alerts on `reinit` and `power_down`, so keep the `event` and `action` names stable.

```json
{"type": "event", "event": "attempt", "action": "reinit", "attempt": 3, "ok": true, "took_ms": 615, "model": "scd41", "name": "LivingRoom", "sensor": "1cab65073b57", "status": "0x0000", "since_data_s": 52, "uptime_s": 3601, "fw": "1.29.0", "version": "3.3.0"}
```

## What NOT to do

- Don't remove watchdog feeding from any loop, or lengthen a sleep/wait beyond `config.WDT_TIMEOUT_MS` without chunking it.
- Don't reintroduce an unbounded Wi-Fi connect-wait loop.
- Don't add a build/deploy step unless the user explicitly asks for one — deployment is manual file copy today.
- Don't put firmware/code version info in `config.py` — that file is per-device settings only; version lives in `main.py`.
- Don't bring back `itk_pico`. Log with `kdmp.log`; Wi-Fi and UDP come from `kdmp.net`.
- Don't edit `kdmp/*.py` only inside the submodule checkout. Edit the standalone kdmp clone.
- Don't let a destination be a hostname: a DNS lookup could stall the main loop.

## Machine-specific notes (private, not committed)

@~/.claude/local/pico-temperature.md
