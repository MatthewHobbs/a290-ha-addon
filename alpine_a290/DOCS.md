# Alpine A290 app

Logs in to your **My Alpine** account, reads your car's data (battery, charging, location,
climate) every few minutes, and publishes it to Home Assistant — you enter your login once
on the Configuration page, no files to edit.

Polls your Alpine A290 through the Renault/Kamereon API and publishes the data to
Home Assistant via MQTT auto-discovery.

## What it looks like

The app deploys a ready-made, phone-friendly dashboard (standard and/or a Bubble Card
version). With the optional `charger_*` options set, a **Smart Charging** section is added.

| Standard dashboard                                                                                                                   | Bubble dashboard                                                                                                                 | Smart Charging                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Standard dashboard](https://raw.githubusercontent.com/MatthewHobbs/a290-ha-addon/main/docs/screenshots/standard-iphone-15-pro.png) | ![Bubble dashboard](https://raw.githubusercontent.com/MatthewHobbs/a290-ha-addon/main/docs/screenshots/bubble-iphone-15-pro.png) | ![Smart Charging pop-up](https://raw.githubusercontent.com/MatthewHobbs/a290-ha-addon/main/docs/screenshots/smart-charging-iphone-15-pro.png) |

_(Rendered by the UI-test harness with sample data — no real account or location data.)_

## Before you start — install these first

It needs **Home Assistant 2026.8.1 or newer** (the dashboards are render-tested on that version
and on the current stable release).

The app **deploys the standard dashboard for you by default** (`deploy_dashboard: standard`),
so install its frontend cards via **HACS → Frontend** _before you start the app for the
first time_ — otherwise the dashboard renders as _"Custom element doesn't exist"_ with broken
tiles. You also need the **Mosquitto broker** app (the app's MQTT connection is
auto-discovered from it).

| Install via HACS → Frontend | Needed for                            |
| --------------------------- | ------------------------------------- |
| **card-mod** + **Mushroom** | both dashboards                       |
| **Button Card**             | **both** dashboards                   |
| **Browser Mod**             | pop-ups on the **standard** dashboard |
| **Bubble Card**             | the **bubble** dashboard only         |

Install Mosquitto and the cards above **before first start**, so the dashboard renders
correctly the first time. (The car's location uses Home Assistant's built-in `map` card — no
map plugin or API key needed.) Don't want a dashboard deployed? Set `deploy_dashboard: none`.

### Finding your VIN and account id

- **VIN** (required): the 17-character vehicle identification number — on your **My Alpine**
  app (vehicle details), your registration document (V5C), or the windscreen base. Enter it
  in **uppercase**.
- **account id** (optional): leave it **blank** and the app auto-discovers your
  My Alpine/Kamereon account on login. Only set it if you have multiple accounts and need to
  pin a specific one.

## Configuration

| Option                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `username`                 | Your My Alpine app email.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `password`                 | Your My Alpine app password.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `account_id`               | Your Kamereon account id. **Optional** — leave blank to auto-discover it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `vin`                      | Your vehicle VIN (uppercase).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `locale`                   | Pick from the dropdown (e.g. `en_GB`, `fr_FR`, `de_DE`). Sets the API region, the drive side (right-hand drive for `en_GB`/`en_IE`, left-hand drive otherwise — used for heated-seat mapping), and distance units (**miles** for `en_GB`, **km** otherwise). The country is derived from this, so there is no separate country option.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `poll_interval`            | Seconds between polls (60–3600, default 300).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `battery_capacity_kwh`     | `52` or `40`. Must be set — the API reports capacity as 0; used to derive charge-session energy.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `stale_hours`              | How many hours the car may go without reporting before **Data Stale** turns on (default 36). This measures the age of the reading the car last sent, not how recently the add-on polled. **36 hours is deliberately longer than a normal parking gap**: the car only reports when it is powered off at the end of a journey, so a shorter threshold turns this on every night for a car that is simply parked. The same threshold also drives **Poll Failing**, which turns on when the add-on itself has not reached Renault for this long.                                                                                                                                                                                                                                                                                                |
| `publish_location`         | `true` by default — publishes the car's GPS as `device_tracker.alpine_a290_location`. Set `false` and the app fetches no location, publishes no `device_tracker`, clears any previously-retained GPS off the MQTT broker (the tracker's discovery config and its `location/attributes`/`location/state` topics are all cleared), and removes the **Refresh Location** button (its command is ignored too), for a zero location footprint. `gps_precision` (below) only applies when this is `true`.                                                                                                                                                                                                                                                                                                                                         |
| `enable_refresh_location`  | `false` by default, and you should usually leave it off. It shows the **Refresh Location** button, which asks the car for a fresh GPS fix. **On a parked car this is destructive:** the car is asleep and normally cannot get a fix, and its "no position" answer then _replaces_ the last known position that Renault holds — with a current timestamp, so it looks like fresh data. Only completing a journey restores it, which for a car you drive occasionally can mean weeks. Your car is not harmed, and Home Assistant hides the bad value — but Renault's own app will show "unable to geolocate your vehicle" until you next drive. There is also little to gain: the car only commits its position when you switch it off, so a parked car has nothing newer to give. Turning this on requires `publish_location: true` as well. |
| `gps_precision`            | Decimal places the car's GPS is rounded to before publishing (1–6, default **4** ≈ 11 m). Coarsens the location on the retained MQTT topic for privacy; raise to 5–6 for a more precise map pin, lower to 2–3 for more privacy. Only relevant when `publish_location: true`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `precondition_temperature` | Target cabin temperature (°C, 16–27) for the **Start Climate** button. Leave it empty to use the car's own preconditioning temperature.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `log_level`                | `info` normally. `debug` adds more of the add-on's own messages but no API detail; use `debug_dump` to diagnose the API.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `debug_dump`               | `false` by default. When `true`, logs the decoded data from all readable API endpoints **once per restart**, to help diagnose what your car does/doesn't expose. Redaction is **best-effort**: it masks your VIN, account id, username/password, contact and identifier fields, GPS, vehicle delivery/registration dates, privacy-mode settings and the build-spec render URLs — but it can't guarantee every field is caught, so treat the whole dump as personal data and **do not paste it publicly** (share it privately if you need help). Turn off again once captured (it's verbose). Prefer this over `log_level: debug` for API diagnostics: the add-on suppresses the library's own debug logging, which would carry the raw, unredacted responses.                                                                               |
| `deploy_dashboard`         | `standard` (default), `bubble`, `both`, or `none`. Auto-installs that dashboard — see below. `both` installs the standard dashboard at your `dashboard_url_path` and the bubble one with a `-bubble` suffix (e.g. `alpine-a290` and `alpine-a290-bubble`). Set `none` to skip dashboard deployment.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `dashboard_url_path`       | URL slug for the deployed dashboard (default `alpine-a290`; with `both`, the bubble one is suffixed `-bubble`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `redeploy_dashboard`       | `true` re-pushes the dashboard config on every start while it stays on (to pick up an update); set it back to `false` afterwards. Default `false` so your edits are never overwritten.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `charger_smart_charge`     | _(optional)_ entity id of your EV charger's **smart-charge** switch — see [Smart Charging](#smart-charging-card) below.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `charger_bump_charge`      | _(optional)_ entity id of your charger's **bump/boost-charge** switch — shown on the dashboard as **Charge Now** (your remote "charge now while away", e.g. for Octopus Intelligent).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `charger_target_soc`       | _(optional)_ entity id of your charger's **charge-target %** number.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `charger_target_time`      | _(optional)_ entity id of your charger's **target-time** (ready-by) control.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `charger_dispatching`      | _(optional)_ entity id of any **on/off** entity that's `on` when electricity is cheap — drives the green "Off-peak now" / red "Peak rate" badge. An **off-peak tariff** sensor is the best fit (see below); a `binary_sensor` or `calendar` both work.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## Personal data this add-on processes

The app is self-hosted — there's no central server, and the maintainer never receives your
data. Here's what it handles, and where it lives:

- **Credentials** — your My Alpine username and password, entered on the Configuration page.
  Supervisor stores them in the app's options; they're used only to authenticate to the
  Renault/Kamereon API.
- **Vehicle identifiers** — your VIN and Kamereon account id.
- **Location** — the car's GPS, only when `publish_location: true` (the default). It's
  coarsened per `gps_precision` before being published to a **retained** MQTT topic, so the
  broker holds the last fix until it's overwritten or cleared — turning `publish_location`
  off clears it (see above).
- **Telemetry** — SoC, mileage, plug/charging status, climate schedule, and similar car data.
- **Where it's stored** — options in Supervisor; poll state in the app's `/data`; entity
  state in Home Assistant and on the MQTT broker. The add-on sends nothing anywhere except
  Renault. The **deployed dashboards** do reach out from the browser of whoever views them: the
  Zen Dots font loads from Google Fonts, and the dashboard images load from the jsDelivr CDN.
  Those requests carry the viewer's IP address and no car data. Set `deploy_dashboard: none` and
  host the font and images yourself to avoid them.
- **Logs** — normal logs never contain credentials. API/HTTP error strings are **redacted**
  (VIN and account id masked) before they're logged or shown on the status panel.
  `debug_dump: true` logs full API responses through a best-effort redactor (see above) —
  still don't paste those publicly. `log_level: debug` does not help with API problems: at that
  level the underlying `renault-api` library would log raw, unredacted API responses, so the
  add-on suppresses those records. `debug_dump` is the redacted way to see them.

## Smart Charging card

If you control charging through a smart-charging integration — e.g. **[Octopus Energy /
Intelligent Octopus](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy)**, Ohme,
Zappi, Wallbox — you can show those controls on the deployed dashboard next to the car's
data. Set the `charger_*` options above to your charger's entity ids; leave them blank (the
default) and nothing is added. Each blank one is skipped, so you can map just the controls
you have. Where they appear depends on the dashboard:

- **Standard dashboard** — a **"Smart Charging"** block (a heading + Mushroom cards styled to
  match the Climate/Charging Presets — coloured icons, no light inputs) is inserted **directly
  beneath the Climate/Charging Presets** section, including the off-peak badge.
- **Bubble dashboard** — a **"Smart Charging"** tab is added to the main menu, opening a
  pop-up: smart- and bump-charge as **compact toggles on one line** (styled like the other
  command buttons — the icon lights up when on), a **charge-target slider** showing the live
  **%** with a marker at **80%** (Alpine's recommended target) to drag to, a **target-time
  dropdown**, and — if `charger_dispatching` is set — an **off-peak rate badge** showing the
  current rate (green **"Now: Off-peak"** / red **"Now: Peak rate"**) plus the cheap-window
  times in **24-hour** (e.g. `Off-peak 23:30–05:30`).

Both are read-write — toggling a switch or moving the slider controls your charger directly.

**Filling in the entity ids.** Open **Developer Tools → States**, filter on `intelligent`
(or your charger's integration), and copy the exact ids. For Octopus Intelligent they look
like the example below — note `<charger-id>` is your **charger's serial** (a UUID), _not_
your account number, and the domains differ (`switch` / `number` / `select` / `binary_sensor`):

```yaml
# <charger-id> is your charger's serial, e.g. 00000000_0009_4000_XXXX_XXXXXXXXXXXX
charger_smart_charge: switch.octopus_energy_<charger-id>_intelligent_smart_charge
charger_bump_charge: switch.octopus_energy_<charger-id>_intelligent_bump_charge
charger_target_soc: number.octopus_energy_<charger-id>_intelligent_charge_target
charger_target_time: select.octopus_energy_<charger-id>_intelligent_target_time
# Off-peak badge — point at your tariff's off-peak sensor (<meter-id> is your electricity
# meter serial, a different id from the charger above):
charger_dispatching: binary_sensor.octopus_energy_electricity_<meter-id>_off_peak
```

**Which sensor for the off-peak badge?** The badge just needs an entity that's `on` when
it's a good time to charge. Pick by what you care about:

- **Cheapest price (recommended)** — your tariff's **off-peak** sensor, e.g.
  `binary_sensor.octopus_energy_electricity_<meter-id>_off_peak`. It's `on` for the whole
  cheap window (e.g. 23:30–05:30), which is exactly what "Off-peak now / Peak rate" means.
- **Greenest energy** — Octopus's `calendar.octopus_energy_<account>_greener_nights` (lowest
  -carbon window). Works too (a calendar is `on` during its event), though the label still
  reads "Off-peak".
- **Car actively charging** — the `…_intelligent_dispatching` `binary_sensor` is `on` only
  while Octopus is mid-dispatch (plugged in + charging), so the badge is green less often.

Paste each id exactly — a stray trailing space shows as **"Entity not found"** on the card.
The controls are added when the dashboard is deployed. If you add the entities after the
dashboard already exists, set `redeploy_dashboard: true`, restart, then set it back to `false`.

## Dashboard auto-deploy (optional)

Set `deploy_dashboard` to `standard`, `bubble`, or `both` and the app will install the
dashboard(s) for you — **no raw-editor paste, no `configuration.yaml` edits, and nothing
to copy into `/config/www`**. On start it:

1. Reads the chosen dashboard YAML **bundled in the app** and rewrites its image
   references to the **jsDelivr CDN** (served from this app's own repo).
2. Registers the **Zen Dots** Google font as a Lovelace resource.
3. Creates the dashboard (at `dashboard_url_path`) via the Home Assistant API and pushes
   its config.

It is **create-once** — if the dashboard already exists it is left untouched (your edits
are safe). To pull in an updated layout, set `redeploy_dashboard: true`, restart, then set it
back to `false`; while it is on, every start overwrites your edits.

**Still required (these can't be automated):** install the frontend cards via HACS —
**card-mod** and **Mushroom** (both dashboards), **Button Card** (both dashboards),
**Browser Mod** (the standard dashboard's pop-ups), and **Bubble Card** (the bubble
dashboard). The optional **pretty-location** and **test-mode** features are a small manual
package under [dashboards/](https://github.com/MatthewHobbs/a290-ha-addon/tree/main/alpine_a290/dashboards/)
(`Packages/`, `Templates/`).

### Kamereon account id

Leave `account_id` blank and the app auto-discovers your My Alpine/Kamereon
account on login. Only set it if you have multiple accounts and need to pin a
specific one.

### If API Auth Failure turns on

Renault refused the sign-in. Check `username` and `password` on the Configuration tab and
restart. If they are right, Renault may require two-factor sign-in (an emailed code) for your
account: the app cannot complete that, so it keeps showing API Auth Failure and retrying.

### If a redeployed dashboard shows "Entity not found"

Since 1.28.5 every entity is published with a pinned id (`default_entity_id`), so this
cannot happen to a new install or a new entity — but an entity registered before then, or
before the "Alpine A290" device's area was set, keeps the id it already has. See **Entity
ids with an area prefix** under [Entities](#entities) for why, and for the fix (including
the near-instant route: delete the device and restart).

## Status panel

The app adds a **read-only "Alpine A290" panel to the Home Assistant sidebar**. It shows
the latest poll at a glance — battery, range, charging, plug, climate,
charge limits and diagnostics — without needing a dashboard. It is **read-only** (it never
changes anything), **auth-gated by Home Assistant**, and stores no credentials or precise
location. The bundled dashboards remain the richer view; the panel is the quick glance.

The panel's `GET /api/state` JSON (what it polls) is served on the app's health port.
Home Assistant ingress gates the panel UI, but the port itself sits on the app's container
network, so another app/container on the same Docker network could read `/api/state`
directly. It exposes vehicle **telemetry** (SoC, mileage, plug/charging status) but **no
credentials and no raw GPS**, and any error strings on it are redacted (no VIN/account id).

The buttons and number entities work by the app subscribing to `alpine_a290/cmd/#` on the
MQTT broker — anything able to publish to that topic can trigger a control (horn, lights,
climate, charge-limit sliders). That's inherent to MQTT discovery, not a bug in the app; if
your broker is shared with other apps or devices, restrict who can publish to
`alpine_a290/cmd/#` with a broker ACL.

## Requirements

- The **Mosquitto broker** app (the MQTT connection is auto-discovered).

## When the values actually update

**Most of what this app shows is only refreshed when the car finishes a journey.** The add-on
polls Renault every `poll_interval` seconds, but the _car_ does not report continuously — it
commits a batch of data when it is **powered off** and then goes to sleep. Polling a sleeping car
returns the same trip-end values indefinitely.

Example of the pattern, on a car parked after a drive that ended at about 12:00 UTC (times
illustrative) — three separate endpoints all frozen near the moment the car was switched off:

| Reading                                                | Last reported by the car |
| ------------------------------------------------------ | ------------------------ |
| Battery, range, plug/charging state (`battery-status`) | 12:00                    |
| Location / GPS (`location`)                            | 12:00                    |
| Climate (`hvac-status`)                                | a little earlier         |

Eight hours later, still parked, every one of those is unchanged.

**So a value that looks "stuck" on a parked car is almost always correct and simply
trip-end-old.** It will not move until the car is driven again. Specifically:

- **Mileage** and **Location** commit together when the car is powered off. They are trip-end events, not
  live telemetry — a parked car keeps serving its last committed position, which is why the map
  pin does not follow anything while the car sits.
- **Battery, range, plug and charging status** refresh while the car is _awake_ — for a couple of
  minutes after it is powered on, and during a charge session — then freeze with everything else once it
  sleeps.
- **Climate** (`hvac_last_activity`) updates when the climate system runs, including a remote
  preconditioning start.

`sensor.alpine_a290_last_updated` always tells you when the **car** last reported, as distinct
from `…_last_successful_poll`, which tells you when the **add-on** last reached Renault. If the
first is old and the second is recent, the add-on is working and the car has not reported since —
usually because it has not been driven. The add-on cannot tell that apart from the car's own link
to Renault failing, which is why the dashboard tile says **Last Seen** rather than guessing.

**`binary_sensor.alpine_a290_data_stale` measures the car, not the connection.** It turns on
after `stale_hours` without the car reporting — so a car parked overnight will show it on, and
**that is expected, not a fault**: the readings really are older than the threshold you set. It
is answering "how old is this data", which is the honest answer for a sleeping car.

If what you want instead is "can the add-on reach Renault", that is a separate entity:
`binary_sensor.alpine_a290_poll_failing`. The two are deliberately distinct — a parked car is
`data_stale: on` and `poll_failing: off`, which together read as "the add-on is working, the car
has not reported since its last journey". Raise `stale_hours` if you would rather it
tolerated your normal parking gap.

## Entities

Published via MQTT discovery under the **Alpine A290** device, e.g.
`sensor.alpine_a290_battery_level`, `…_range`, `…_plug_status`,
`…_charging_status`, `…_charging_power`, `…_mileage`.

A car that has a charge schedule programmed also exposes it (read-only, from the same settings
used for preconditioning — not a control): `…_charge_schedule_mode`,
`…_scheduled_charge_start`, `…_scheduled_charge_duration`. The programmed **climate**
(preconditioning) schedule is exposed too: `…_climate_schedule_mode` and `…_climate_ready_time`
(the days + times the cabin is set to be ready, e.g. `Mon 07:00, Fri 08:30`). These show
_unavailable_ when no schedule is set.

**Charge limits** are exposed as two writable sliders (set via `set_battery_soc`, published
only when the car supports the `soc-levels` endpoint): `number.alpine_a290_minimum_soc`
(15–45 %) and `number.alpine_a290_charge_target_soc` (55–100 %). These are **`number.` sliders,
not `sensor.`s** — if you upgraded from an early version that published them as sensors, delete
the leftover `sensor.alpine_a290_soc_*` entities HA shows as _unavailable_ (Settings →
Devices & Services → Entities → filter _Unavailable_).

**Entity ids with an area prefix.** If the Alpine A290 device was put in an area _before_ its
entities were first registered, Home Assistant named them after the area too
(`sensor.garage_alpine_a290_battery_level`), and the bundled dashboards, which use
`sensor.alpine_a290_…`, show those tiles as unavailable. Since 1.28.5 every entity is published
with a pinned id, so this cannot happen to a new install or a new entity, but Home Assistant never
renames an entity it has already registered. To repair an affected install either rename each
prefixed entity to the pinned id (Settings → Devices & Services → Entities → the entity → settings
cog → _Entity ID_), which keeps its history, or delete the Alpine A290 device (Settings → Devices &
Services → MQTT → the device → _Delete_) and restart the add-on, which re-creates every entity
under the pinned ids with fresh history.

### Control buttons

The app publishes a button for each remote action the car supports (it probes
`supports_endpoint()` at startup and only ships the buttons that are available, so you
won't see a control your A290 rejects):

| Button               | Action                                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sound Horn**       | Briefly sounds the horn.                                                                                                                                |
| **Flash Lights**     | Flashes the headlights.                                                                                                                                 |
| **Start Climate**    | Starts preconditioning to `precondition_temperature`, or to the car's own setting when the option is empty.                                             |
| **Stop Climate**     | Stops preconditioning.                                                                                                                                  |
| **Start Charging**   | _Requests_ an immediate charge by disabling any scheduled-charge programs. New via renault-api 0.5.13 — see note.                                       |
| **Refresh Location** | Forces a fresh GPS fix. **Opt-in:** only shown when `enable_refresh_location: true` (default `false`). _(May report forbidden on the A290 — see note.)_ |

A second press of the **same** button is ignored while the first is still being sent (which can
take up to a minute) and within 5 seconds of the first press; the add-on log says so. That way a
double-tap cannot send the car the action twice. A press that failed before reaching the car (for
example, the login to Renault failed) does not count, so you can retry straight away. Different
buttons are independent, and the charge-limit sliders are never ignored.

> Remote **charge-start** (renault-api 0.5.13) works by _clearing the car's own scheduled-charge
> programs_ to trigger an immediate charge. **It only does anything if you use the car's built-in
> charge timer.** If your charging is scheduled **externally — e.g. Octopus Intelligent** — the car
> has no internal programs to clear, so the button is a **no-op** (tested on a real A290: the car
> stays "Waiting to Charge"). For those setups, start a charge with the dashboard's **Charge Now**
> button (your tariff's bump/boost — e.g. Octopus Bump Charge) or the car's physical charge-flap
> timer button. Remote
> charge-_stop_ stays unavailable — stop at the charger. **Refresh Location** may
> return _forbidden_ when pressed — harmless if so, but it may simply not work.

### Last Charge

The **Last Charge** sensors (`…_last_charge_start`, `…_end`, `…_soc_recovered`,
`…_energy_recovered`, `…_duration`, `…_average_power`, `…_type`, …) report your most recent
completed charge. When the car exposes Renault's recent-charges history, the app reads that
**authoritative per-session record** and uses it directly. If the history isn't available yet
for a just-finished session, the app falls back to figures it works out live from the battery
polls, then replaces them with the official record once Renault posts it — so the tiles are
always populated and settle on the real numbers. No configuration is needed; it's automatic.
On a fresh install these read _unknown_ until the A290 completes its first charge.
