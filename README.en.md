<div align="center">

<img src="logo.png" alt="Smart Service" width="160">

# Worx Vision Cloud PLUS (Smart Service)

### Worx Landroid Vision, Vision Cloud and RTK mowers in Home Assistant: control, RTK map, schedule and diagnostics.

<br>

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SmartServicePL&repository=worx_vision_cloud_plus_github&category=integration)

[![Version](https://img.shields.io/github/v/release/SmartServicePL/worx_vision_cloud_plus_github?style=flat-square&label=version)](https://github.com/SmartServicePL/worx_vision_cloud_plus_github/releases)
[![HACS](https://img.shields.io/badge/HACS-Default-41bdf5?style=flat-square)](https://hacs.xyz/)
[![Home Assistant](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fworx_vision_cloud_plus_github%2Fmain%2Fhacs.json&query=%24.homeassistant&label=Home%20Assistant&color=41bdf5&style=flat-square&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)

[Polski](README.md) · **English**

</div>

---

## Features

The integration uses the community `pyworxcloud` library and adds a cleaner Home Assistant entity layer for Vision mowers.

- **Control:** native `lawn_mower` entity (start, pause, dock), one-time mowing with runtime, edge cutting and experimental zone selection, an on-demand edge cutting button.
- **Mower settings:** rain delay, schedule time extension, lawn area and perimeter, edge distance (Vision); switches for firmware auto update, mower lock, native schedule, Smart edge cutting and Save the hedgehogs. Firmware (OTA) install from the `update` entity when Worx exposes it.
- **Schedule:** summary, next scheduled mowing time and a Home Assistant calendar.
- **RTK map:** a camera with a map rendered from the private Worx map API, with a recent trail overlay, and the robot position as a `device_tracker`. The optional RTK address sensor (OpenStreetMap Nominatim) is disabled by default.
- **State and service:** battery, status, errors, connectivity, mowing readiness, blade and battery service counters, cloud/MQTT and firmware capability diagnostics. Daily mowing statistics from the cloud and estimated locally, kept separate.
- **10 languages:** Polish, English, German, French, Dutch, Spanish, Italian, Swedish, Norwegian (Bokmål) and Danish. Entity names, states and options follow the language selected in Home Assistant; schedule summaries, weekdays and calendar events use the Home Assistant system language. English is used for other languages.

Full entity list: [docs/entities.md](docs/entities.md).

## Requirements

- a Worx Landroid Vision / Vision Cloud / RTK mower;
- a Worx Landroid app account (the same e-mail and password);
- Home Assistant at the version shown on the badge above or newer.

## Installation

### HACS

1. Click **Open in HACS** (button above) or search HACS for **Worx Vision Cloud PLUS**.
2. Install the integration and restart Home Assistant.

### Manual

1. Copy the `custom_components/worx_vision_cloud` directory to `/config/custom_components/worx_vision_cloud`.
2. Restart Home Assistant.

## Configuration

1. **Settings** → **Devices & services** → **Add integration** → **Worx Vision Cloud PLUS**.
2. Enter the same e-mail and password as in the Worx Landroid app and the cloud: `worx`, `kress` or `landxcape`. Most users should keep SSL verification enabled.
3. Raw data entities (for debugging, disabled by default) can be turned on later with **Configure** on the integration card.

Service intervals are separate `number` entities for each mower: blades every given number of hours (default 100 h), optionally every given number of days (off by default), battery every given number of charge cycles (default 500). The Worx Wiki suggests replacing Vision blades after roughly 100–200 operating hours or every 1–2 months; adjust the intervals to your mower and lawn.

### Automations

The smart mowing schedule blueprint lives in a separate repository, [worx_vision_cloud_plus_automation](https://github.com/SmartServicePL/worx_vision_cloud_plus_automation), together with its guide and the **My Home Assistant** import button.

### Schedule and mowing statistics

“Next scheduled mowing” is the time of the next enabled slot in the mower's native weekly schedule. The entity is unavailable when the schedule is disabled or paused with party mode. It does not predict starts from Home Assistant automations.

Worx reports `area_mowed` as a cumulative covered-area counter, not as “mowed today”. The integration stores the counter at midnight and shows separately:

- **Total covered area** — the unmodified Worx counter;
- **Area mowed today (cloud)** — today's increase of the counter;
- **Daily progress (cloud)** — the daily cloud increase divided by the lawn area;
- **Estimated area/progress** — locally measured blade-active time multiplied by the mower's long-term efficiency.

Cloud data refreshes whenever `pyworxcloud` refreshes its data (every 5–10 minutes), with a 15-minute fallback refresh, but can lag because the private Worx server may be out of date. Estimated values move while the mower works, but they are estimates, not measurements. Covered area includes overlapping passes, so it can exceed the lawn area. On the first day after installing, the current counter becomes the baseline and the daily cloud value starts at zero.

### RTK map

For compatible Vision Cloud / RTK mowers the integration tries to read the private Worx map server and renders the map as a Home Assistant camera (SVG). The map can include the mowing boundary, excluded areas, markers and the station (when available), the current robot position and a recent trail kept in Home Assistant memory.

The current-zone sensor resolves the zone from the RTK position against the lawn polygons. The map camera exposes separate `current_zone_*` and `first_zone_*` attributes so the first configured zone is not mistaken for the robot's current location.

The map is not a video stream. It updates when Home Assistant receives new data from the Worx cloud or when the integration refreshes API data.

Example RTK map card: [docs/dashboard-card-example.yaml](docs/dashboard-card-example.yaml).

### RTK address

The **RTK address** sensor is disabled by default. When enabled, it sends the mower's rounded coordinates to OpenStreetMap Nominatim and keeps the result for 24 hours.

> **Privacy:** enable this sensor only if you accept sending approximate mower coordinates to the address lookup service. RTK coordinates can reveal the location of a home or garden. Lookups are rounded, cached and throttled to respect the public Nominatim service.

## Privacy and bug reports

RTK maps and addresses can contain precise garden geometry and coordinates. Do not publish debug dumps, Home Assistant `.storage` files, tokens, serial numbers, raw API responses or screenshots showing exact locations. Remove private data from logs and screenshots before reporting. See [SECURITY.md](SECURITY.md).

For bug reports, prefer the file from **Download diagnostics** on the integration or device page. It contains the mower state, the raw cloud data and the product details, without login data, serial numbers, UUID, MAC addresses, MQTT details, the RTK position and all coordinates; the RTK map is reduced to the number of boundaries and zones. Optional raw data entities never expose the RTK position or other coordinates.

## Limitations

- The Worx / Positec cloud API is not officially public. Some endpoints used here were reverse-engineered and can change without notice. This is an unofficial integration, not Worx software.
- Zone selection is reliable only where the mower protocol supports it. Older boundary-wire mowers accept one zone. Some Vision/RTK firmware, including the reported WR312E 3.46.x, ignores zone IDs in the available MQTT one-time mowing command, even though the official app selects zones through another, undisclosed route. Vision/RTK zone selection is therefore experimental: an empty selection starts normal all-zone mowing, and when zones are sent to a Vision/RTK mower the integration writes a warning to the Home Assistant log.
- The cloud does not reliably tell a charging stop apart from the end of the whole mowing cycle. The integration therefore has no “mowing finished” sensor.

## Support

- Bugs and ideas: [GitHub issues](https://github.com/SmartServicePL/worx_vision_cloud_plus_github/issues).
- Contact: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)
- If the integration helps you, you can support Smart Service: [Revolut](https://revolut.me/smartserwis)
- Full changelog: [CHANGELOG.md](CHANGELOG.md) · Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)

## Credits, trademarks and license

- Uses the [`pyworxcloud`](https://github.com/MTrab/pyworxcloud) library.
- Translations (fr, de, nl, es, it, sv, nb, da) and localisation: [@ADNPolymerase](https://github.com/ADNPolymerase).
- Worx, Landroid, Kress and LandXcape are trademarks of their owners. The integration is not affiliated with Worx or Positec.
- The code is released under the [MIT](LICENSE) license.

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>MIT license. © Smart Service Tczew and contributors.</sub>

</div>
