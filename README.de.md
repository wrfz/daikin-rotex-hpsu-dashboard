[English](README.md) | **Deutsch** | [Italiano](README.it.md) | [Français](README.fr.md)

# Daikin/Rotex HPSU Dashboard

> [!CAUTION]
> ### Dieses Dashboard wird nicht mehr weiterentwickelt
>
> Der Nachfolger ist die Home-Assistant-Integration **[Daikin Heat Pump Control](https://github.com/wrfz/daikin-heat-pump-control)**. Sie bringt
> das Dashboard als Panel und als Card mit und liest und schreibt die Wärmepumpe selbst über CAN und
> UART; auf dem ESP32 läuft statt der bisherigen ESPHome-Komponenten nur noch eine kleine
> Bridge-Firmware. Die [Migrationsanleitung](https://github.com/wrfz/daikin-heat-pump-control/blob/main/docs/migration.de.md) übernimmt den
> Verlauf der Entities. Dieses Dashboard funktioniert weiter wie bisher, bekommt aber keine Updates
> oder Fehlerbehebungen mehr.

<br>

Eine Dashboard-Karte für Home Assistant, die eine Daikin/Rotex HPSU-Wärmepumpe als Live-Schema zeigt:
Kältekreis, Heizwasser, Warmwasserspeicher und Betriebsdaten auf einen Blick. Die Werte kommen von den
ESPHome-Komponenten für den CAN-Bus und die UART-Schnittstelle der HPSU.

<img src="images/hpsu-dashboard.png" alt="HPSU Dashboard" width="800" />

## Funktionen

- Kältekreis mit Verdichter, Lüftern, Expansionsventil, 4-Wege-Ventil, Unterkühlung und Überhitzung
- Heizkreis mit Umwälzpumpe, Durchfluss, Vorlauf-/Rücklauftemperaturen, Bypass und Wasserdruck
- Warmwasserspeicher mit Temperatur, Soll, Mischer und Heizstab
- Info-Feld mit Fehlercode, Modus, thermischer und elektrischer Leistung, COP und Raumtemperaturen
  (Zeilen sortierbar)
- Drei Layouts, anpassbare Farben, abschaltbare Animationen
- Grafischer Editor, der die Sensoren automatisch aus den CAN- und UART-Geräten zuordnet

## Voraussetzungen

- Home Assistant 2026.11 oder neuer
- Eine Daikin/Rotex HPSU, angebunden über ESPHome:
  - CAN: [Daikin-Rotex-HPSU-CAN](https://github.com/Trunks1982/Daikin-Rotex-HPSU-CAN)
  - UART (optional, für die Werte des Kältekreises): [esphome-components](https://github.com/wrfz/esphome-components)

## Installation

1. Marketplace in Home Assistant öffnen.
2. Rechts oben das Menü mit den drei Punkten öffnen und **Benutzerdefinierte Repositorys** wählen.
3. `https://github.com/wrfz/daikin-rotex-hpsu-dashboard` eingeben und den Typ **Dashboard** wählen.
4. **Hinzufügen** klicken und die Karte installieren.
5. Den Browser neu laden (falls die Karte nicht erscheint, den Cache leeren).

## Einrichtung

Die Karte wirkt am besten in einer Ansicht vom Typ **Panel**, dort füllt sie den ganzen Bildschirm:

1. Im Dashboard eine neue Ansicht anlegen und als Typ **Panel (einzelne Karte)** wählen.
2. Die Karte **HPSU Dashboard** hinzufügen.
3. Im Editor, Reiter **Geräte**, auf **Sensoren aus Geräten übernehmen** klicken (siehe unten).
4. Im Reiter **Sensoren** die Zuordnung prüfen und Sensoren aus anderen Quellen ergänzen (COP,
   elektrische Leistung, Raumtemperatur, …).

### Editor

| Reiter | Inhalt |
|--------|--------|
| Darstellung | Layout, Animationen, Farben von Hintergrund, Textfeldern und Text |
| Geräte | CAN- und UART-Gerät, Sensoren aus den Geräten übernehmen |
| Sensoren | Zuordnung jedes Werts zu einer Entity, gruppiert nach Funktion oder Bus, mit Suche. Die Zeilen des Info-Felds lassen sich per Ziehen sortieren. |

### Sensoren aus Geräten übernehmen

Im Reiter **Geräte** setzt der Knopf **Sensoren aus Geräten übernehmen** die Sensoren der Karte auf die
Entities der CAN- und UART-Geräte. Dafür liest die Karte die Manifeste der ESPHome-Komponenten (Firmware
mit ESPHome 2026.1 oder neuer) über die Aktionen `esphome.<knoten>_rotex_can_manifest` und
`esphome.<knoten>_rotex_uart_manifest`. Das Manifest nennt zu jedem Wert der Komponente den Namen aus der
YAML; über die Entity-Registry findet die Karte die Entity dazu, auch wenn ihre entity_id in Home Assistant
umbenannt wurde.

- Ist kein Gerät gewählt, ermittelt die Karte es: das Gerät, bei dem alle Entities des Manifests vorkommen
  (bei mehreren gleichen Geräten das, dessen Name zum Knotennamen passt).
- Jeder Wert, den das Manifest kennt, wird ersetzt, auch von Hand gewählte. Werte, die das Manifest des
  Geräts nicht hat (z. B. in der YAML nicht konfiguriert), und Werte aus anderen Quellen (COP, elektrische
  Leistung, Raum-Soll, …) bleiben unverändert.
- Vor dem Übernehmen zeigt der Editor jede Änderung (alt → neu) zur Bestätigung.

## Optionen

Alles lässt sich im Editor einstellen. Die Optionen in der Konfiguration der Karte:

| Option | Beschreibung |
|--------|--------------|
| `layout` | `glass-light` (Standard), `glass-dark` oder `glass-petrol` |
| `language` | `de`, `en` oder `it`. Ohne die Option folgt die Karte der Sprache von Home Assistant; bei jeder anderen Sprache zeigt sie Deutsch. |
| `animations` | `false` hält alle Animationen an (Standard: an) |
| `background` | `show: false` blendet den Hintergrund aus; `color: [r, g, b]`, `opacity: 0–100` |
| `box` | Textfelder: `fill: [r, g, b]`, `fill_opacity`, `border: [r, g, b]`, `border_opacity` |
| `text` | `value_color: [r, g, b]`, `label_color: [r, g, b]` |
| `can_device`, `uart_device` | Geräte-IDs des CAN- und UART-Geräts (setzt der Editor) |
| `can_entities`, `uart_entities` | Schlüssel des Werts → Entity, siehe Tabelle unten |
| `info_entities` | Zeilen des Info-Felds als Liste aus `key` und `entity`; die Reihenfolge der Liste ist die Reihenfolge der Zeilen |

Ohne `background`, `box` und `text` gilt der Stil des Layouts.

## Werte

| Schlüssel | Bus | Wert |
|-----------|-----|------|
| `ta` | CAN | Außentemperatur |
| `ta2` | CAN | Außentemperatur 2 |
| `umwaelzpumpe` | CAN | Umwälzpumpe (%) |
| `umwaelzpumpe_an_aus` | CAN | Umwälzpumpe an/aus |
| `durchfluss` | CAN | Durchfluss (L/h) |
| `ruecklauf` | CAN | Rücklauftemperatur |
| `vorlauf_1` | CAN | Vorlauftemperatur TV |
| `vorlauf_bh_1` | CAN | Vorlauftemperatur TVBH |
| `vorlauf_soll` | CAN | Vorlauf-Soll |
| `spread` | CAN | Spreizung Vorlauf/Rücklauf |
| `wasserdruck` | CAN | Wasserdruck |
| `kompressor_an_aus` | CAN | Verdichter an/aus |
| `speicher` | CAN | Warmwassertemperatur |
| `speicher_soll` | CAN | Warmwasser-Soll |
| `mischer` | CAN | Warmwasser-Mischer (%) |
| `bypass` | CAN | Bypass-Ventil (%) |
| `expansion_valve` | UART | Expansionsventil (pls) |
| `four_way_valve` | UART | 4-Wege-Ventil |
| `pressure_equalization` | UART | Druckausgleich |
| `kondensat` | UART | Temperatur Flüssigkeitsleitung |
| `subcooling` | UART | Unterkühlung (K) |
| `ruecklauf_2` | UART | Rücklauftemperatur |
| `verdampfer` | UART | Verdampfertemperatur |
| `hot_gas` | UART | Heißgastemperatur |
| `discharge_superheat` | UART | Überhitzung Heißgas (K) |
| `saturation_temp` | UART | Sättigungstemperatur |
| `refrigerant_pressure` | UART | Kältemitteldruck |
| `vorlauf_2` | UART | Vorlauftemperatur TV |
| `vorlauf_bh_2` | UART | Vorlauftemperatur TVBH |
| `luefter` | UART | Lüfterdrehzahl |
| `verdichter` | UART | Verdichterdrehzahl |
| `hot_gas_condenser` | – | Heißgas am Kondensator (externer Sensor) |
| `buh_power` | – | Leistung Heizstab |
| `fehlercode` | CAN | Fehlercode (Info-Feld) |
| `betriebsmodus` | CAN | Modus (Info-Feld) |
| `betriebsart` | CAN | Betriebsart (Info-Feld) |
| `thermische_leistung` | CAN | Thermische Leistung (Info-Feld) |
| `el_power` | – | Elektrische Leistung (Info-Feld) |
| `cop` | – | COP (Info-Feld) |
| `t_room_is` | – | Raum-Ist (Info-Feld) |
| `room_setpoint` | – | Raum-Soll (Info-Feld) |

Werte mit Bus „–“ kommen aus anderen Quellen (z. B. Energiezähler oder Template-Sensor). Wo CAN und UART
denselben Wert liefern (Vorlauf, Rücklauf), zeigt die Karte beide.

## Entwicklung

Die Karte (`dist/hpsu-dashboard-card.js`) wird nicht eingecheckt, sondern gebaut:

    npm ci
    npx parcel build        # oder: npx parcel watch

Die Layouts (`dist/*.svg`) sind Quellen und liegen im Repository.

Bei jedem Push und jedem Pull Request baut die Pipeline die Karte (`.github/workflows/build.yml`). Ein
gepushter Tag erzeugt einen Release-Entwurf mit der Karte und den Layouts als Assets
(`.github/workflows/release.yml`).
