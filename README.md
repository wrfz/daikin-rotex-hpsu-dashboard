**English** | [Deutsch](README.de.md) | [Italiano](README.it.md) | [Français](README.fr.md)

# Daikin/Rotex HPSU Dashboard

> [!CAUTION]
> ### This dashboard is no longer developed
>
> Its successor is the Home Assistant integration **[Daikin Heat Pump Control](https://github.com/wrfz/daikin-heat-pump-control)**. It brings
> the dashboard as a panel and as a card and reads and writes the heat pump over CAN and UART itself;
> the ESP32 only runs a small bridge firmware instead of the previous ESPHome components. The
> [migration guide](https://github.com/wrfz/daikin-heat-pump-control/blob/main/docs/migration.md) keeps the history of the entities. This
> dashboard keeps working as it is, but it gets no more updates or fixes.

<br>

A Home Assistant dashboard card that shows a Daikin/Rotex HPSU heat pump as a live schematic: refrigerant
circuit, heating water, hot water tank and operating data at a glance. Values come from the ESPHome
components for the CAN bus and the UART interface of the HPSU.

<img src="images/hpsu-dashboard.png" alt="HPSU Dashboard" width="800" />

## Features

- Refrigerant circuit with compressor, fans, expansion valve, 4-way valve, subcooling and superheat
- Heating circuit with circulation pump, flow rate, flow/return temperatures, bypass and water pressure
- Hot water tank with temperature, setpoint, mixer and backup heater
- Info box with error code, mode, thermal and electric power, COP and room temperatures (rows can be reordered)
- Three layouts, adjustable colours, animations that can be switched off
- Visual editor that assigns the sensors automatically from the CAN and UART devices

## Requirements

- Home Assistant 2026.11 or newer
- A Daikin/Rotex HPSU connected via ESPHome:
  - CAN: [Daikin-Rotex-HPSU-CAN](https://github.com/Trunks1982/Daikin-Rotex-HPSU-CAN)
  - UART (optional, for the refrigerant circuit values): [esphome-components](https://github.com/wrfz/esphome-components)

## Installation

1. Open the Marketplace in Home Assistant.
2. Open the menu with the three dots at the top right and select **Custom repositories**.
3. Enter `https://github.com/wrfz/daikin-rotex-hpsu-dashboard` and select the type **Dashboard**.
4. Click **Add**, then install the card.
5. Reload the browser (clear the cache if the card does not appear).

## Setup

The card is best used on a view of type **Panel**, so it fills the whole screen:

1. Create a new view in the dashboard and set its type to **Panel (single card)**.
2. Add the card **HPSU Dashboard**.
3. In the editor, tab **Devices**, click **Load entities from devices** (see below).
4. Check the assignment in the tab **Sensors** and add sensors from other sources (COP, electric power,
   room temperature, …).

### Editor

| Tab | Content |
|-----|---------|
| Appearance | Layout, animations, colours of background, boxes and text |
| Devices | CAN and UART device, loading the sensors from the devices |
| Sensors | Assignment of each value to an entity, grouped by function or by bus, with search. The rows of the info box can be reordered by dragging. |

### Load entities from devices

In the tab **Devices**, the button **Load entities from devices** sets the sensors of the card to the
entities of the CAN and UART devices. The card reads the manifests of the ESPHome components (firmware
built with ESPHome 2026.1 or newer) via the actions `esphome.<node>_rotex_can_manifest` and
`esphome.<node>_rotex_uart_manifest`. The manifest names every value of the component as it is called in
the YAML; the card finds the matching entity in the entity registry, even if its entity_id was renamed in
Home Assistant.

- If no device is selected, the card determines it: the device that has all entities of the manifest
  (with several identical devices, the one whose name matches the node name).
- Every value the manifest knows is replaced, including values chosen by hand. Values missing from the
  device's manifest (e.g. not configured in the YAML) and values from other sources (COP, electric power,
  room setpoint, …) stay unchanged.
- Before anything is applied, the editor lists every change (old → new) for confirmation.

## Options

Everything can be set in the editor. The options in the card configuration:

| Option | Description |
|--------|-------------|
| `layout` | `glass-light` (default), `glass-dark` or `glass-petrol` |
| `language` | `de`, `en` or `it`. Without this option the card follows the Home Assistant language; for any other language it shows German. |
| `animations` | `false` stops all animations (default: on) |
| `background` | `show: false` hides the background; `color: [r, g, b]`, `opacity: 0–100` |
| `box` | Text boxes: `fill: [r, g, b]`, `fill_opacity`, `border: [r, g, b]`, `border_opacity` |
| `text` | `value_color: [r, g, b]`, `label_color: [r, g, b]` |
| `can_device`, `uart_device` | Device IDs of the CAN and UART devices (set by the editor) |
| `can_entities`, `uart_entities` | Value key → entity, see the table below |
| `info_entities` | Rows of the info box as a list of `key` and `entity`; the order of the list is the order of the rows |

Without `background`, `box` and `text`, the style of the layout applies.

## Values

| Key | Bus | Value |
|-----|-----|-------|
| `ta` | CAN | Outdoor temperature |
| `ta2` | CAN | Outdoor temperature 2 |
| `umwaelzpumpe` | CAN | Circulation pump (%) |
| `umwaelzpumpe_an_aus` | CAN | Circulation pump on/off |
| `durchfluss` | CAN | Flow rate (L/h) |
| `ruecklauf` | CAN | Return temperature |
| `vorlauf_1` | CAN | Flow temperature TV |
| `vorlauf_bh_1` | CAN | Flow temperature TVBH |
| `vorlauf_soll` | CAN | Flow setpoint |
| `spread` | CAN | Spread flow/return |
| `wasserdruck` | CAN | Water pressure |
| `kompressor_an_aus` | CAN | Compressor on/off |
| `speicher` | CAN | Hot water temperature |
| `speicher_soll` | CAN | Hot water setpoint |
| `mischer` | CAN | Hot water mixer (%) |
| `bypass` | CAN | Bypass valve (%) |
| `expansion_valve` | UART | Expansion valve (pls) |
| `four_way_valve` | UART | 4-way valve |
| `pressure_equalization` | UART | Pressure equalization |
| `kondensat` | UART | Liquid line temperature |
| `subcooling` | UART | Subcooling (K) |
| `ruecklauf_2` | UART | Return temperature |
| `verdampfer` | UART | Evaporator temperature |
| `hot_gas` | UART | Hot gas temperature |
| `discharge_superheat` | UART | Discharge superheat (K) |
| `saturation_temp` | UART | Saturation temperature |
| `refrigerant_pressure` | UART | Refrigerant pressure |
| `vorlauf_2` | UART | Flow temperature TV |
| `vorlauf_bh_2` | UART | Flow temperature TVBH |
| `luefter` | UART | Fan speed |
| `verdichter` | UART | Compressor speed |
| `hot_gas_condenser` | – | Hot gas at the condenser (external sensor) |
| `buh_power` | – | Backup heater power |
| `fehlercode` | CAN | Error code (info box) |
| `betriebsmodus` | CAN | Mode (info box) |
| `betriebsart` | CAN | Mode of operation (info box) |
| `thermische_leistung` | CAN | Thermal power (info box) |
| `el_power` | – | Electric power (info box) |
| `cop` | – | COP (info box) |
| `t_room_is` | – | Room temperature (info box) |
| `room_setpoint` | – | Room setpoint (info box) |

Values with bus "–" come from other sources (e.g. an energy meter or a template sensor). Where CAN and UART
deliver the same value (flow, return), the card shows both.

## Development

The card (`dist/hpsu-dashboard-card.js`) is not committed but built:

    npm ci
    npx parcel build        # or: npx parcel watch

The layouts (`dist/*.svg`) are sources and live in the repository.

On every push and pull request the pipeline builds the card (`.github/workflows/build.yml`). Pushing a tag
creates a draft release with the card and the layouts as assets (`.github/workflows/release.yml`).
