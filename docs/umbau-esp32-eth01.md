# Umbau auf ESP32-ETH01

Diese Anleitung beschreibt den Umbau des WLAN-Zaehleradapters im Hauswirtschaftsraum (ESP8266) auf einen kabelgebundenen ESP32-ETH01 / WT32-ETH01 (v1.4) und das Firmware-Update des bereits vorhandenen PV-Adapters. Sie basiert auf dem tatsaechlich durchgefuehrten Umbau im Dezember 2026.

## Zielbild

```text
Itron Zweirichtungszaehler --SML--> bitShake UART-Lesekopf --+
Gaszaehler (Reedkontakt) --Impulse----------------------------+--> ESP32-ETH01 (Tasmota SML)
DS18B20 Temperaturfuehler --1-Wire----------------------------+         |
                                                                     Ethernet
                                                                        |
PV-Zaehler --SML--> UART-Lesekopf --> ESP32-ETH01 (Tasmota SML) --> MQTT-Broker in Home Assistant
                                                                        |
                                                               Home Assistant Energy
```

## Bestand vor dem Umbau

Der alte HWR-Adapter war ein ESP8266 mit Tasmota 12.4 per WLAN:

| Funktion | GPIO (ESP8266) | Hinweis |
| --- | --- | --- |
| SML-Lesekopf | GPIO3 (RX0) | nicht GPIO5, wie frueher hier dokumentiert |
| Gaszaehler | GPIO4 | Impulszaehler mit Pull-up |
| D0-Zaehler Wallbox | GPIO15 | entfaellt, die Wallbox liefert ihre Werte inzwischen selbst |
| DS18B20 | GPIO14 | lieferte nie Werte: das Tasmota-Image enthielt keinen DS18x20-Treiber |

## Hardware

- ESP32-ETH01 / WT32-ETH01 v1.4 (ESP32-D0WD-V3, Dual Core, 4 MB Flash)
- bitShake SmartMeterReader-UART, 3 bis 5 V
- **stabiles 5-V-Netzteil** (mindestens 500 mA) fuer das Board
- USB-Seriell-Adapter mit 3,3-V-Pegel zum Flashen (z. B. FTDI)
- Ethernet-Anschluss am Einbauort

## Belegung am ESP32-ETH01

| Leitung | Pin am ETH01 | Hinweis |
| --- | --- | --- |
| bitShake `TX` | `RXD` (= IO5) | bitShake `RX` bleibt offen |
| bitShake `VCC` / `GND` | `3V3` / `GND` | 3,3 V schont den ESP32-Eingang |
| Gas-Reedkontakt | `IO4` + `GND` | interner Pull-up per Script |
| DS18B20 Daten | `IO14` | mit 4,7 kOhm nach 3V3 |
| DS18B20 `VCC` / `GND` | `3V3` / `GND` | |
| Netzteil | `5V` / `GND` | |

Nicht verwenden:

- `IO12`: Strapping-Pin. Ein Pull-up (z. B. vom DS18B20) laesst das Board nicht mehr starten.
- `IO0`, `IO1`, `IO3`: Boot-Modus und serielle Konsole.
- `IO2`, `IO15`: Strapping-Pins, als Eingang nur mit Vorsicht.

## Firmware

Verwendet wird die Tasmota-Firmware von ottelo mit SML-Treiber und Script-Interpreter:

- Releases: <https://github.com/ottelo9/tasmota-sml-images/releases>
- Datei: `tasmota32_ottelo_tas.zip` (Generic ESP32 mit Ethernet, Scripter). Die `_tc`-Variante nutzt TinyC statt Scripts und passt nicht zu den Scripts in diesem Repo.
- Getestet mit Version 16.0.0.7 (Dezember 2026).

### Flashen per USB (macOS/Linux mit esptool)

Der Tasmota-Web-Flasher funktioniert laut ottelo derzeit nicht. esptool geht zuverlaessig:

```bash
uv venv esptool-venv && uv pip install --python esptool-venv/bin/python esptool
```

Anschluss zum Flashen:

| USB-Seriell-Adapter | ESP32-ETH01 |
| --- | --- |
| `TX` | `RX0` (IO3) |
| `RX` | `TX0` (IO1) |
| `GND` | `GND` |
| – | `IO0` an `GND` (Download-Modus) |

**Wichtig:** Das Board ueber das 5-V-Netzteil versorgen, nicht ueber den 3V3-Ausgang des Adapters. Ein FTDI liefert dort nur etwa 50 bis 100 mA. Ergebnis sind Lesefehler beim Flashen und eine Neustartschleife, sobald Funk oder Ethernet starten. Nach einigen solchen Abstuerzen bleibt Tasmota dauerhaft im Safeboot haengen.

```bash
esptool --port /dev/cu.usbserial-XXXX chip-id
esptool --port /dev/cu.usbserial-XXXX --baud 230400 write-flash 0x0 tasmota32_ottelo_tas.factory.bin
```

Der Adapter hat in der Regel keine Leitung an `EN`. Nach jedem esptool-Aufruf deshalb das Board einmal stromlos machen (Bruecke `IO0`-`GND` bleibt gesteckt, solange weiter geflasht wird). Zum Starten der Firmware die Bruecke entfernen und neu einschalten.

### Grundeinrichtung ueber die serielle Konsole

Ab Werk steht das Modul auf `ESP32-DevKit`, Ethernet ist also aus. Ueber den USB-Seriell-Adapter (115200 Baud) einstellen:

```text
Module 5
SetOption128 1
Backlog DeviceName Stromzaehler-HWR-ETH; Topic stromzaehler_hwr
Backlog TelePeriod 20; Timezone 99; TimeStd 0,0,10,1,3,60; TimeDst 0,0,3,1,2,120; MqttUser <MQTT_USER>
```

- `Module 5` = WT32-Eth01, danach startet das Board neu und holt sich per DHCP eine Adresse.
- `SetOption128 1` erlaubt Befehle ueber die HTTP-API (`/cm?cmnd=...`).
- Ein Befehl wie `Topic` loest einen Neustart aus. Was danach in derselben `Backlog`-Zeile steht, geht verloren, deshalb zwei Zeilen.
- Das MQTT-Passwort in der Weboberflaeche unter `Configuration -> MQTT` eintragen, nicht ins Repo.
- DS18B20: `GPIO14 1312` (DS18x20).

### Neue Ethernet-MAC

Tasmota 16 leitet die Ethernet-MAC anders ab als aeltere Versionen: Statt Grund-MAC + 3 ist es jetzt eine lokal verwaltete Adresse (erstes Byte + 2, letztes Byte + 1). Der Router sieht deshalb ein neues Geraet und vergibt eine neue IP. Feste IP-Zuordnung im Router auf die neue MAC umstellen. Home Assistant erkennt das Geraet weiter ueber MQTT und die unveraenderte Grund-MAC.

### Firmware-Update an einem laufenden WT32-ETH01

**Kein Update ueber die Weboberflaeche (`Firmware Upgrade`).** Tasmota startet dafuer in den Safeboot, und dessen Minimalfirmware bringt am WT32-ETH01 kein Ethernet hoch. Das Geraet ist dann nicht mehr erreichbar und laesst sich nur noch per USB retten. Updates deshalb per USB mit dem Factory-Image wie oben flashen. In unserem Fall blieben dabei die Einstellungen und das Script erhalten. Vorher trotzdem sichern: `Configuration -> Backup Configuration` und das Script aus `Tools -> Edit Script` kopieren.

## Script einspielen

1. Script aus [`tasmota/hwr-stromzaehler-esp32-eth01.script`](../tasmota/hwr-stromzaehler-esp32-eth01.script) unter `Tools -> Edit Script` einfuegen.
2. PVOutput-Key und System-ID eintragen (oder den `>T`-Teil entfernen).
3. `Script enable` anhaken, speichern.
4. Pruefen:

```bash
curl "http://<HWR_TASMOTA_IP>/cm?cmnd=Status%2010"
```

### Hinweis zu `smlj` in Tasmota 16

Seit Tasmota 16 sendet der SML-Treiber einen Wert erst per MQTT, wenn der Zaehler ihn mindestens einmal geliefert hat. ottelo empfiehlt `smlj=smlj|8` im `>B`-Teil, um das alte Verhalten zurueckzuholen. **Hier bewusst nicht verwendet:** Ohne angeschlossenen Zaehler schickt das Script dann Nullwerte. Ein Zaehlerstand 0 und danach wieder der echte Wert erzeugt in Home Assistant Energy einen riesigen Sprung. Ohne `smlj` entfernt die Tasmota-Integration die Sensoren voruebergehend und legt sie mit denselben Entitaets-IDs wieder an, sobald Daten kommen.

## Umzug im Hauswirtschaftsraum

1. Neues Board am Schreibtisch flashen und einrichten (siehe oben). MQTT erst nach dem Einbau aktivieren, sonst meldet sich das Board mit Nullwerten bei Home Assistant.
2. Letzten Gas-Zaehlerstand des alten Adapters notieren.
3. Alten Adapter abklemmen, neuen nach der Belegungstabelle anschliessen, Lesekopf aufsetzen.
4. Gas-Impulszaehler setzen: `Sensor53 c1 <Impulse>` (mit Leerzeichen; die Form `c1=<Impulse>` antwortet mit `counter1: 0` und setzt nichts) mit `Impulse = Zaehlerstand_m3 * 100 - 755405`. Den letzten Stand liefert die Historie von `sensor.tasmota_hwr_gas_hwr_gas_bezug` in Home Assistant. Der Zaehler bleibt ueber Neustarts erhalten.
5. Erst jetzt MQTT einschalten: `MqttPassword` und `MqttHost` setzen und pruefen, ob die Werte in Home Assistant ankommen.
6. Den DS18B20 kann man spaeter nachruesten: GPIO14 ist schon als DS18x20 belegt. Ohne Fuehler steht beim Start im Log `DSB: Sensors found 0`.

## Home Assistant

Mit Tasmota-Auto-Discovery legt Home Assistant die Sensoren selbst an. Ein neues Board hat eine andere MAC und damit neue Entitaeten (Suffix `_2` oder mit dem Geraetenamen als Praefix, z. B. `sensor.stromzaehler_hwr_eth_hwr_pow_total_in`). Damit Vorlagen-Sensoren, Energy-Dashboard und Verbrauchszaehler-Helfer ohne Luecke weiterlaufen:

1. Altes Tasmota-Geraet in Home Assistant entfernen. Am saubersten geht das, indem man die gespeicherten (retained) Discovery-Topics `tasmota/discovery/<ALTE_MAC>/config` und `.../sensors` mit leerer Nachricht und `retain: true` ueberschreibt, z. B. per Aktion `mqtt.publish`. Dann entfernt die Integration das Geraet selbst, und es taucht nicht wieder auf.
2. Die neuen Entitaeten auf die bisherigen Entitaets-IDs umbenennen.
3. Optional Geraet in HA umbenennen (z. B. `Zaehler-HWR`) und die Sensoren nur `Bezug`, `Einspeisung`, `Leistung`, `Gas` nennen. Home Assistant stellt den Geraetenamen voran.

Alternativ die MQTT-Sensoren aus [`homeassistant/mqtt-sensors.yaml`](../homeassistant/mqtt-sensors.yaml) verwenden:

```yaml
mqtt: !include homeassistant/mqtt-sensors.yaml
```

Energy-Dashboard:

- Netzverbrauch: `sensor.hwr_netzbezug_total`
- Rueckspeisung: `sensor.hwr_netzeinspeisung_total`
- Solarproduktion: `sensor.pv_erzeugung_total`
- Gas: `sensor.hwr_gas_total`

## Fehlersuche

Keine Stromwerte:

- Lesekopf drehen oder genauer aufsetzen.
- `TX` des Lesekopfs muss an `RXD` (IO5).
- Script muss aktiviert sein; in der Konsole `Sensor53 r` ausfuehren.

Neustartschleife oder nur Safeboot:

- Versorgung pruefen (5-V-Netzteil, nicht 3V3 vom USB-Adapter).
- Bleibt das Board im Safeboot, das Factory-Image erneut per USB schreiben.

Board nicht im Netz:

- Modul muss `WT32-Eth01` sein (`Module 5`).
- Neue Ethernet-MAC im Router suchen (siehe oben).

Werte in Tasmota, aber nicht in Home Assistant:

- MQTT-Verbindung und Topic pruefen.

Energy akzeptiert Sensor nicht:

- Einheit `kWh` bzw. `m³`, `device_class: energy` bzw. `gas`, `state_class: total_increasing`.
