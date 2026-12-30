# Dehumidifier Tank Card

[![Release](https://img.shields.io/github/v/release/airox2001/dehumidifier-tank-card)](https://github.com/airox2001/dehumidifier-tank-card/releases)
[![License: MIT](https://img.shields.io/github/license/airox2001/dehumidifier-tank-card)](LICENSE)

A Home Assistant card for **any dehumidifier** (a `humidifier.*` entity with `device_class: dehumidifier`, any brand or integration),
with an **animated water tank**, humidity and target, modes, fan speed, energy and the alarms a dehumidifier can have,
in **four styles**: futuristic, industrial, sport and retro.

![Dehumidifier Tank Card in its four styles](images/styles.png)

*Italiano più sotto ⬇️*

## What it shows

- **The dehumidifier and its water tank**, drawn and animated: water level with waves, bubbles and drops while it is drying
- **Current humidity** (big) and the **target humidity**: tap the target to pick a value from a list or type one
- **Tank level** in %, or **FULL / OK** from a "tank full" sensor, or **REMOVED** when the tank is out
- **Room temperature**, **power** and **today's energy** with its **cost**
- **Modes** (`available_modes` of the entity) and **fan speed** (a `select`, or a `fan` with preset modes or speed steps) as buttons
- **Alarms**, each only when its sensor is configured: tank full, tank removed, clean the filter, defrosting, too cold to work,
  humidity high for too long, connection lost, device error, device offline
- On/off button with a **double tap** confirmation; tap the drawing or the name to open the usual Home Assistant details

One file, no dependencies, no requests to other servers. Italian labels by default, English with `lang: en`.

## The four styles

| Style | Look |
|---|---|
| `futuristic` (default) | dark glass, neon cyan, Orbitron digits |
| `industrial` | brushed metal panel, amber buttons, yellow and black hazard stripe |
| `sport` | dark carbon-look panel, red racing accents, slanted italic labels |
| `retro` | cream enamel appliance, round humidity dial, teal buttons, Righteous font |

The same card with alarms (tank full, filter, high humidity, tank removed, defrosting, cold room, error, connection lost):

![Alarms in the four styles](images/alarms.png)

## Installation

The card is not in the HACS default catalog yet. Install it as a custom repository:

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=airox2001&repository=dehumidifier-tank-card&category=plugin)

- **Add from link:** click the button above (My Home Assistant), then *Download*.
- **HACS, custom repository:** HACS → ⋮ → *Custom repositories* → add `https://github.com/airox2001/dehumidifier-tank-card`, type *Dashboard* → open *Dehumidifier Tank Card* → *Download*.

Then reload the browser.

**Manual:** copy `dehumidifier-tank-card.js` to `/config/www/` and add the resource `/local/dehumidifier-tank-card.js` (type *JavaScript module*) in Settings → Dashboards → Resources.

## Configuration

The smallest configuration:

```yaml
type: custom:dehumidifier-tank-card
entity: humidifier.dehumidifier
```

If you pick the card from the card list instead, it starts with the first dehumidifier it finds.

| Key | Default | Description |
|---|---|---|
| `entity` | **required** | A `humidifier.*` entity. Target humidity (`humidity`, `min_humidity`, `max_humidity`, `target_humidity_step`), `current_humidity`, `mode` / `available_modes` and `action` come from it. |
| `name` | friendly name | Title. |
| `style` | `futuristic` | `futuristic`, `industrial`, `sport` or `retro`. |
| `lang` | `it` | `it` or `en`. |
| `humidity` | auto | Sensor of the current humidity (%). Without it the card uses the entity's `current_humidity`. |
| `temperature` | auto | Room temperature sensor (°C, °F or K). Enables the *too cold* alarm. |
| `power` | auto | Power sensor (W or kW). |
| `energy` | auto | Energy total (Wh, kWh or MWh): today's kWh from the recorder statistics, every 5 minutes. Hidden if the statistic is not available. |
| `price` | – | Price per kWh: a number or an `input_number` / `sensor` id. Shows today's cost. |
| `currency` | `€` | Currency after the cost. |
| `tank_level` | – | Tank level sensor in % (or without unit). 100 % = tank full. |
| `tank_full` | – | `binary_sensor` / `sensor`: on (`on`, `full`, `true`, `problem`…) = tank full. Without `tank_level` the tank shows FULL or OK (OK is an indicative level, not a measure). |
| `tank_missing` | – | `binary_sensor` / `sensor`: on = tank removed. |
| `filter` | – | `binary_sensor` (on = clean the filter), a text sensor (alarm on `dirty`, `replace`, `clogged`, `blocked`, `needs cleaning`, `clean filter`, `clean needed`, `change`, `problem`, `alarm`, `detected`, `on`, `true`, `yes`, `1`; a bare `clean` is ambiguous and is **not** an alarm) or a numeric sensor of filter life: alarm at or below `filter_min`. |
| `filter_min` | `5` | Filter life threshold (same unit as the sensor, usually %). Negative = default. |
| `defrost` | – | `binary_sensor`: on = defrosting (information). |
| `error` | – | Error sensor: alarm when the state is not one of `off`, `false`, `no`, `0`, `00`, `none`, `null`, `ok`, `normal`, `no_error`, `noerror`, `E0` (any case; spaces and dashes count as `_`, so `No error`, `no-error` and `NO_ERROR` are the same); the code is shown. A `binary_sensor` on = error. |
| `online` | – | Connectivity `binary_sensor` or text sensor: `off`, `disconnected`, `offline` (also `false`, `no`, `0`) = connection lost; `on`, `connected`, `online` = connected; any other state is ignored. |
| `fan` | – | Fan speed: a `select` (options), or a `fan` with `preset_modes`, or a `fan` with `percentage_step` (up to 10 levels; a step above 200 hides the row). |
| `temp_min` | `5` | °C (converted if the sensor is in °F or K). Below it: *too cold to work*. Needs `temperature`. |
| `humidity_max` | `70` | % for the *humidity high* alarm (0-100, otherwise default). |
| `humidity_minutes` | `60` | Minutes above `humidity_max` before the alarm. Negative = default. Counted in the browser and kept in localStorage per entity and per `humidity_max`; if the card has not been open for more than 5 minutes the count starts again. |
| `auto` | `true` | Find `humidity`, `temperature`, `power` and `energy` among the sensors of the **same device** (skipping hidden, disabled, diagnostic and config entities), only by `device_class` and unit (humidity + `%`, temperature + °C/°F/K, power + W/kW, energy + Wh/kWh/MWh). Keys you set always win. `false` turns it off. |

### Examples

Everything a typical dehumidifier integration offers, retro style, in English:

```yaml
type: custom:dehumidifier-tank-card
entity: humidifier.dehumidifier
name: Cellar
style: retro
lang: en
tank_level: sensor.dehumidifier_tank_level
tank_full: binary_sensor.dehumidifier_tank_full
tank_missing: binary_sensor.dehumidifier_tank_removed
filter: binary_sensor.dehumidifier_filter
defrost: binary_sensor.dehumidifier_defrost
error: sensor.dehumidifier_error
online: binary_sensor.dehumidifier_connected
fan: select.dehumidifier_fan_speed
price: 0.27
```

Sensors chosen by hand, stricter humidity alarm, price from a helper:

```yaml
type: custom:dehumidifier-tank-card
entity: humidifier.laundry_dehumidifier
style: industrial
lang: en
auto: false
humidity: sensor.laundry_humidity
temperature: sensor.laundry_temperature
power: sensor.laundry_plug_power
energy: sensor.laundry_plug_energy
price: input_number.energy_price
currency: "€"
humidity_max: 65
humidity_minutes: 45
temp_min: 8
```

The card is set up in YAML. In a dashboard: Add card → Manual, then paste one of these.

### Alarms

Each alarm appears only when its entity is configured (or found by `auto`): tank full, tank removed, filter, defrosting,
too cold, humidity above `humidity_max` for `humidity_minutes`, connection lost, device error, and **offline** when the main
entity is `unavailable` / `unknown`.

### Controls

- **On/off:** double tap. The first tap shows "Tap again to confirm" ("Tocca di nuovo per confermare") for 3 s and stores the
  command; the second tap sends that stored command. A state change of the entity cancels it. With the keyboard the focus
  stays on the button, so a second Enter confirms (holding Enter does not).
- **Target humidity:** tap the target to open a list (min to max by step) with a field to type a value.
  One `humidifier.set_humidity` per choice. If min/max are missing the control does nothing.
- **Mode** and **fan:** one tap, one call. Nothing is sent when the entity is unavailable.
- Tapping the drawing or the name opens the Home Assistant details (Enter / Space with the keyboard).

## Good to know

- If `entity` does not exist (a typo, or a renamed entity) the card says *Entity not found: `<id>`* (*Entità non trovata*
  in Italian) and shows the dehumidifier by itself as soon as the entity appears.
- `entity` must be a `humidifier.*` entity; anything else is a configuration error.
- With `auto` the card never trusts a name: a sensor is used only if its `device_class` and unit fit, so a diagnostic
  Wi-Fi sensor or a battery voltage is never read as power or humidity.
- Sensors that are `unavailable` or `unknown` show "—" and never raise an alarm; a missing target range never sends a command.
- Today's energy needs the energy sensor to have long-term statistics (a `total_increasing` sensor, as energy sensors usually are).

## Fonts

Orbitron, Rajdhani and Righteous are embedded in the file (woff2, latin subset): the card makes no request to other servers
(no Google Fonts, no CDN). System fonts are used as fallback.

## Italiano

Scheda per **qualsiasi deumidificatore** in Home Assistant (entità `humidifier.*` con `device_class: dehumidifier`, di
qualunque marca): vasca dell'acqua disegnata e animata, umidità attuale e obiettivo, modi, ventola, potenza, energia e costo di
oggi, e gli allarmi (vasca piena o tolta, filtro, sbrinamento, stanza troppo fredda, umidità alta troppo a lungo, connessione
persa, errore, offline). Quattro stili: `futuristic`, `industrial`, `sport`, `retro`. Etichette in italiano di serie
(`lang: en` per l'inglese).

- **Installazione:** non ancora nel catalogo predefinito di HACS: pulsante *Add from link* qui sopra, oppure HACS → ⋮ →
  *Archivi digitali personalizzati* → `https://github.com/airox2001/dehumidifier-tank-card`, tipo *Dashboard* → *Scarica*.
  A mano: `dehumidifier-tank-card.js` in `/config/www/` e risorsa `/local/dehumidifier-tank-card.js` (modulo JavaScript).
- **Configurazione minima:** `type: custom:dehumidifier-tank-card` e `entity: humidifier.<id>`; tutte le chiavi sono nella
  tabella qui sopra. Con `auto` (attivo di serie) umidità, temperatura, potenza ed energia si trovano da sole fra i sensori dello
  stesso dispositivo, solo per `device_class` e unità.
- **Accensione e spegnimento** con doppio tocco: il primo tocco mostra «Tocca di nuovo per confermare» per 3 secondi, il secondo
  manda proprio quel comando; se nel frattempo lo stato cambia, la conferma si annulla.
- Se l'entità non esiste la scheda scrive «Entità non trovata: `<id>`».

## License

MIT for the code (see [LICENSE](LICENSE)), SIL Open Font License 1.1 for the fonts (see [OFL.txt](OFL.txt)).
