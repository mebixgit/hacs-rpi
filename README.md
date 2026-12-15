# Raspberry Pi Server Info for Home Assistant

A HACS custom integration that shows **information about the Raspberry Pi that runs Home Assistant** – using *only* the data Home Assistant itself already has access to.

* ✅ No SSH, no passwords, no agents, no add-ons, no extra packages
* ✅ Works on Home Assistant OS / Supervised (full feature set) and on Container / Core installs on a Pi (system sensors)
* ✅ One device with sensors for CPU, temperature, memory, disk, uptime, power/throttling, OS, Supervisor, add-ons and updates

## Where the data comes from

| Source | What it gives you |
| --- | --- |
| Supervisor data Home Assistant already fetches (`hassio` integration) | hostname, OS name & version, board, Core / Supervisor versions, health, supported state, add-on counts, update availability, data-disk usage |
| Kernel virtual files visible to the HA container (`/proc`, `/sys`) | CPU usage, load averages, CPU temperature, CPU frequency, RAM, swap, uptime/boot time, Pi model, under-voltage & throttling flags |
| Home Assistant's own state machine | entity count, integrations loaded, automations, Home Assistant process memory |

Entities are only created for values that are actually available on your install.

## Install with HACS

1. Push this repository to your GitHub account.
2. In Home Assistant open **HACS → ⋮ → Custom repositories**.
3. Add your repository URL, category **Integration**.
4. Search for **Raspberry Pi Server Info**, click **Download**, then **restart Home Assistant**.
5. Go to **Settings → Devices & services → Add integration → Raspberry Pi Server Info**.

### Manual install

Copy `custom_components/rpi_server_info` into the `custom_components` folder of your Home Assistant config directory and restart.

## Options

After setup use **Configure** on the integration to change the update interval (10 – 600 seconds, default 30).

## Entities

**Sensors:** CPU usage, CPU temperature, CPU frequency, load average (1/5/15 min), memory usage / used / total, swap usage, Home Assistant process memory, disk usage / used / free / total, last boot, model, hostname, operating system, OS version, board, machine type, architecture, kernel, Core version, Supervisor version, add-ons installed / running, entities, integrations loaded, automations.

**Binary sensors:** under-voltage (now + since boot), CPU throttled, frequency capped, soft temperature limit, Supervisor unhealthy, system unsupported, OS / Core / Supervisor update available.

## Notes

* Under-voltage / throttling flags depend on the Pi firmware exposing `get_throttled` (or the `rpi_volt` hwmon driver) to the container. If your kernel doesn't expose it, those entities are simply not created.
* "Last boot" is the Pi's boot time, not Home Assistant's restart time.
