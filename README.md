# AWTRIX NG Fahrzeit (Waze) – Home Assistant Blueprint

[![Blueprint in Home Assistant öffnen](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/leschNUX/homeasstistant-blueprints
/blob/main/awtrix_ng_fahrzeit.yaml)

Blueprint für **AWTRIX NG** (zum Beispiel Ulanzi TC001, 32×8 Pixel). Er zeigt die Fahrzeit aus einer Waze-Entität an. Darunter stellt ein Punktebalken dar, wie stark die Fahrzeit durch Stau über der normalen Fahrzeit liegt. Du kannst den Blueprint für mehrere Strecken anlegen, jeweils mit eigenem App-Namen.

## Funktionen

- Aktuelle Fahrzeit aus einer Waze-Entität, Farbe abhängig von der Verspätung
- Punktebalken in zwei Darstellungen:
  - **Verzögerungsbalken:** Jeder Punkt steht für X Minuten Verspätung (Standard 2 Minuten). Ohne Verspätung leuchtet ein grüner Punkt.
  - **Verlauf:** Jeder Punkt ist eine zurückliegende Messung, die älteste links. Die Farbe zeigt die Verspätung dieser Messung.
- Farbstufen über Schwellwerte in Prozent über der normalen Fahrzeit
- Optionales Zeitfenster mit Wochentagen, zum Beispiel nur morgens auf dem Arbeitsweg. Außerhalb entfernt der Blueprint die App von der Uhr.
- Layout, Icon, Einheit, Textposition und Farben sind einstellbar
- Verhalten bei fehlenden Daten wählbar: roter Rahmen, App entfernen oder nie ablaufen lassen

Die Waze-Integration liefert nur die Gesamtfahrzeit in Minuten, keine Staustellen entlang der Strecke. Die Punkte zeigen deshalb die Erhöhung gegenüber deiner normalen Fahrzeit und nicht einzelne Streckenabschnitte.

## Voraussetzungen

- AWTRIX NG auf der Uhr, mit MQTT-Verbindung zum selben Broker wie Home Assistant
- MQTT-Integration in Home Assistant
- [Waze Travel Time](https://www.home-assistant.io/integrations/waze_travel_time/) mit einer Sensor-Entität pro Strecke (Zustand in Minuten)
- Für den Verlauf: ein Text-Helfer (`input_text`) mit maximaler Länge 255 pro Strecke
- Optional: ein auf der Uhr gespeichertes Icon, zum Beispiel ein Auto

## Installation

1. Klicke auf den Button oben, bestätige den Import und speichere den Blueprint.
2. Alternativ lege die Datei `awtrix_ng_fahrzeit.yaml` in  
   `config/blueprints/automation/DEIN_USER/` ab und lade die Blueprints neu.
3. Lege bei Bedarf einen Text-Helfer an (Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Text, maximale Länge 255).
4. Erstelle unter Einstellungen → Automationen & Szenen → Blueprints eine Automation daraus.
5. Wähle die Waze-Entität, trage die normale Fahrzeit ohne Stau ein und vergib einen App-Namen, zum Beispiel `arbeit`.

## Einstellungen

### Grundeinstellungen

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `waze_entity` | – | Waze-Sensor mit der Fahrzeit in Minuten |
| `baseline_min` | – | Normale Fahrzeit ohne Stau in Minuten |
| `mqtt_prefix` | `awtrixNG` | MQTT-Präfix der Uhr |
| `app_name` | `fahrzeit` | Name der App, pro Strecke eindeutig |
| `update_minutes` | 5 | Aktualisierungsintervall |
| `stale_minutes` | 20 | Lebensdauer der App ohne neue Daten (bei `none` ignoriert) |
| `expiry_mode` | `mark` | Nach Ablauf: roter Rahmen (`mark`), App entfernen (`remove`) oder nie ablaufen lassen (`none`) |

### Zeitfenster

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `use_window` | aus | Nur im Zeitfenster anzeigen |
| `time_start` / `time_end` | 05:30 / 09:00 | Beginn und Ende, auch über Mitternacht möglich |
| `weekdays` | Mo–Fr | Aktive Wochentage |

### Anzeige und Layout

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `unit_text` | `min` | Einheit hinter der Fahrzeit: keine, `min` oder `m` |
| `icon_id` | leer | Icon-ID, leer = kein Icon |
| `icon_x` | 0 | X-Position des Icons |
| `text_offset_x` | 0 | Verschiebung des Textes in Pixeln |
| `bar_mode` | `delay` | `delay` = Verzögerungsbalken, `history` = Verlauf |
| `bar_pixels` | 32 | Anzahl Punkte |
| `bar_x` / `bar_y` | 0 / 7 | Startposition des Balkens |
| `minutes_per_pixel` | 2 | Minuten Verspätung pro Punkt (Verzögerungsbalken) |
| `show_ok_pixel` | an | Bei keiner Verspätung einen grünen Punkt zeigen |
| `show_bg` / `bg_color` | an / 25, 25, 25 | Hintergrund-Punkte und deren Farbe |

Mit Icon links stellst du zum Beispiel `bar_x` auf 8 und `bar_pixels` auf 24.

### Farben

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `thresholds` | `10,25,50` | Schwellwerte in Prozent über der normalen Fahrzeit |
| `colors` | `#00DD55,#FFFF00,#FF8800,#FF0000` | Farben von gut nach schlecht, eine mehr als Schwellwerte |

### Verlauf

| Eingabe | Standard | Bedeutung |
|---|---|---|
| `history_entity` | leer | `input_text`-Helfer für die Messwerte |
| `sample_minutes` | 5 | Messung alle … Minuten speichern |

## Beispiel

Normale Fahrzeit 25 Minuten, 2 Minuten pro Punkt, Schwellwerte `10,25,50`:

| Aktuelle Fahrzeit | Verspätung | Punkte | Farben |
|---|---|---|---|
| 25 min | 0 min | 1 | grün |
| 29 min | 4 min | 2 | grün, gelb |
| 35 min | 10 min | 5 | grün, gelb, gelb, orange, orange |
| 45 min | 20 min | 10 | bis rot |

## Mehrere Strecken

Lege für jede Strecke eine eigene Automation an:

- eigene Waze-Entität
- eigener App-Name (`arbeit`, `heimweg`, …)
- eigene normale Fahrzeit
- bei Verlauf ein eigener Text-Helfer

Die Apps laufen dann nacheinander im Rotationsprogramm der Uhr. Mit dem Zeitfenster erscheinen sie nur, wann du sie brauchst.

## Hinweise

- Waze wird standardmäßig alle fünf Minuten abgefragt, häufigeres Aktualisieren bringt keine neuen Werte.
- Beim Verlauf wird alle `sample_minutes` Minuten ein Messwert gespeichert. Der Verlauf bleibt nach einem Neustart erhalten.
- Mit `expiry_mode: none` bleibt der letzte Wert auch bei Ausfall von Waze oder Home Assistant sichtbar und kann dann veraltet sein.
- Außerhalb des Zeitfensters sendet der Blueprint bei jedem Durchlauf eine leere Nachricht an das Topic der App. Das entfernt die App, falls sie noch existiert, unabhängig vom Ablaufverhalten.
- Nicht auf allen Uhren getestet. Positionen und Farben können Feinschliff brauchen.

## Fehlersuche

- **Nichts erscheint:** Prüfe in den MQTT-Einstellungen der Uhr den Präfix. Teste in Home Assistant unter Entwicklerwerkzeuge → Aktionen `mqtt.publish` mit dem Topic `awtrixNG/cmd/apps/pushed/test` und einem Payload wie `{"text":"42"}`.
- **App fehlt außerhalb der Zeit:** Das ist gewollt, wenn das Zeitfenster aktiv ist.
- **Verlauf bleibt leer:** Prüfe, ob `history_entity` gesetzt ist, der Helfer 255 Zeichen erlaubt und die Darstellung auf `history` steht. Der erste Messwert kommt erst beim nächsten Messzeitpunkt.
- **Icon fehlt:** Das Icon muss auf der Uhr gespeichert sein, und die ID muss stimmen.
- **Waze-Sensor zeigt `unknown`:** Die Integration braucht nach dem Start einige Minuten für den ersten Wert.

## Credits

- Firmware: [AWTRIX NG](https://blueforcer.github.io/awtrix-ng/) von Blueforcer
- Fahrzeiten: [Waze Travel Time](https://www.home-assistant.io/integrations/waze_travel_time/) für Home Assistant
