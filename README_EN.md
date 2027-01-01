# Home Assistant Electricity Meter

[🇩🇪 Deutsch](README.md) · 🇬🇧 English

Documentation and example configurations for two Tasmota/ESP32 meter readers on the home network:

- Utility room: grid draw and grid feed-in at the Itron bidirectional meter with a bitShake SmartMeterReader-UART, plus a gas meter (pulses) and a DS18B20 temperature sensor.
- PV system: PV generation of the 8 kW system with an ESP32-ETH01 / WT32-ETH01.

![Itron bidirectional meter with bitShake SmartMeterReader-UART on the optical port](docs/images/itron-zweirichtungszaehler-bitshake.jpg)

*Itron bidirectional meter in the utility room with the bitShake SmartMeterReader-UART attached. Serial numbers and codes are blurred.*

The goal is a wired integration of both meters into Home Assistant Energy at:

```text
http://<HOME_ASSISTANT_IP>:8123/energy/overview
```

<br>
<a href="https://www.buymeacoffee.com/thoralf.brandt" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174">
</a>
<br>

## Inventory

| Task | IP | Hardware | Firmware | Readings |
| --- | --- | --- | --- | --- |
| Utility room grid meter + gas | `<HWR_TASMOTA_IP>` | ESP32-ETH01 v1.4 (Ethernet), installed 2026-12-30, DS18B20 since 2026-12-31 | Tasmota 16 (ottelo, Scripter) | Draw, current power, feed-in, gas, temperature |
| PV generation | `<PV_TASMOTA_IP>` | WT32-ETH01 / ESP32-ETH01 | Tasmota 16 (ottelo, Scripter) | PV draw/meter reading, PV power, total PV generation |

The bitShake UART reading head works with 3 to 5 V and sends the SML data serially to the ESP32.

Example Tasmota MQTT topics:

- Utility room: `<HWR_TASMOTA_TOPIC>`
- PV system: `<PV_TASMOTA_TOPIC>`

When moving the utility room adapter to a new ESP32-ETH01 board, set the topic deliberately, e.g. to a descriptive `stromzaehler_hwr`. The Home Assistant YAML must match the topic.

## Relevant references

- ESPHome can read SML directly over UART; to find the OBIS codes, the docs recommend the debug logs of the SML component. See [ESPHome SML](https://esphome.io/components/sml/).
- ESPHome supports wired Ethernet for ESP32 boards. See [ESPHome Ethernet](https://esphome.io/components/ethernet/).
- bitShake describes the Home Assistant connection via MQTT/Tasmota for the SmartMeterReader. See [bitShake Home Assistant support](https://www.bitshake.de/support/home-assistant/).
- Similar projects use ESPHome or Tasmota, UART/SML and Home Assistant, e.g. [Afraskai/ESPHome_smartmeter](https://github.com/Afraskai/ESPHome_smartmeter) and the Home Assistant community example [PoESP32 SML Meter](https://community.home-assistant.io/t/integrate-sml-meter-using-poesp32-replaces-volkszahler-rpi/928723).
- Home Assistant Energy expects long-term energy sensors with matching units and `state_class: total_increasing`. See [Home Assistant Electricity Grid](https://www.home-assistant.io/docs/energy/electricity-grid/).

## Wiring the ESP32-ETH01

Pin assignment on the ESP32-ETH01 / WT32-ETH01:

| Wire | ESP32-ETH01 / WT32-ETH01 | Note |
| --- | --- | --- |
| bitShake `TX` | `RXD` (= GPIO5) | Tasmota `+1,5,s,0,9600,...` |
| bitShake `RX` | – | not needed, leave unconnected |
| bitShake `VCC` / `GND` | `3V3` / `GND` | |
| Gas reed contact | `IO4` + `GND` | Tasmota `+2,4,c,1,-50,...`, internal pull-up |
| DS18B20 data | `IO14` | 4.7 kOhm to 3V3, Tasmota `GPIO14 1312` |
| Power | `5V` / `GND` | stable power supply, at least 500 mA |

Do not use `IO12` for the DS18B20: with a pull-up the board no longer boots.

Notes:

- The reading head sends data, so its `TX` is connected to the ESP32's RX GPIO.
- The existing PV adapter uses GPIO `5` at 9600 baud.
- The ESP32-ETH01 needs a stable power supply. The 3V3 output of a USB serial adapter is not enough (boot loop as soon as radio/Ethernet start). According to its label, the bitShake UART reader is suitable for 3 to 5 V; powered from 3V3, its output stays safely within the ESP32's 3.3 V range.
- The old ESP8266 adapter in the utility room had the reading head on GPIO3 (RX0), not GPIO5.
- The reading head must sit exactly on the meter's optical interface (it is held magnetically). With the wrong orientation you get no or incomplete SML telegrams.

## OBIS codes

### Utility room / grid meter

From the existing Tasmota script:

| Value | OBIS | Tasmota field | Unit | Meaning |
| --- | --- | --- | --- | --- |
| Grid draw meter reading | `1-0:1.8.0*255` | `HWR_Pow.Total_in` | kWh | Energy from the grid |
| Current power | `1-0:16.7.0*255` | `HWR_Pow.Power_curr` | W | Instantaneous power |
| Grid feed-in meter reading | `1-0:2.8.0*255` | `HWR_Pow.Total_out` | kWh | Energy to the utility |
| Gas meter reading | pulse counter GPIO4 | `HWR_Gas.HWR_Gas_Bezug` | m³ | 1 pulse = 0.01 m³, offset matched to the gas meter |

Live example from 2026-10-10:

```json
{
  "HWR_Pow": {
    "Total_in": 46317.3878,
    "Power_curr": 653,
    "Total_out": 38914.2942
  }
}
```

### PV system

From the existing ESP32-ETH01 script:

| Value | OBIS | Tasmota field | Unit | Meaning |
| --- | --- | --- | --- | --- |
| PV draw meter | `1-0:1.8.0*255` | `PV.PVB` | kWh | Secondary value in the PV meter |
| PV power | `1-0:16.7.0*255` | `PV.PVL` | W | Current PV power |
| Total PV generation | `1-0:2.8.0*255` | `PV.PVG` | kWh | PV energy generated |

Live example from 2026-10-10:

```json
{
  "PV": {
    "PVB": 278.7192,
    "PVL": 3,
    "PVG": 69187.8713
  }
}
```

## Setting it up with Tasmota

1. Flash the ESP32-ETH01 over USB with ottelo's `tasmota32_ottelo_tas` firmware ([releases](https://github.com/ottelo9/tasmota-sml-images/releases)), e.g. with esptool. Details in [`docs/umbau-esp32-eth01.md`](docs/umbau-esp32-eth01.md) (German).
2. Set `Module 5` (WT32-Eth01) on the serial console; Ethernet then comes up via DHCP.
3. Connect the reading head: `TX` of the bitShake UART reader to `RXD` (GPIO5), common `GND`, connect power.
4. Enter the script under `Tools -> Edit Script`.
5. Enable `Script enable` and save.
6. Run `Sensor53 r` in the console or restart.
7. Check at `http://<ip>/cm?cmnd=Status%2010` whether the values appear.
8. Configure MQTT to `<MQTT_HOST>:1883`.
9. Create the MQTT sensors in Home Assistant.
10. Select the grid/PV sensors in Home Assistant Energy.

## Home Assistant Energy mapping

In Home Assistant under `Settings -> Dashboards -> Energy`:

- Grid consumption: `sensor.hwr_netzbezug_total`
- Return to grid: `sensor.hwr_netzeinspeisung_total`
- Solar production: `sensor.pv_erzeugung_total`

- Gas: `sensor.hwr_gas_total`

Instantaneous power values such as `Power_curr` or `PVL` are useful for dashboards, but Energy needs the cumulative kWh meter readings.

## Important notes on Tasmota 16 on the WT32-ETH01

- **No firmware update via the web interface.** Safeboot does not bring up Ethernet on the WT32-ETH01, so the device can then only be recovered over USB. Flash updates over USB with the factory image.
- **New Ethernet MAC:** Tasmota 16 derives the Ethernet MAC differently, so the router hands out a new IP. Move the fixed address assignment in the router to the new MAC.
- **`smlj=smlj|8` deliberately not set:** with it, the SML driver sends zeros when no meter data is available, which causes spikes in Home Assistant Energy.
- **Meter readings without `float(0)`:** in the MQTT sensors a missing value would otherwise become 0 and also cause a spike.

## Files

- [`tasmota/pv-esp32-eth01.script`](tasmota/pv-esp32-eth01.script): cleaned-up script for the existing PV adapter.
- [`tasmota/hwr-stromzaehler-esp32-eth01.script`](tasmota/hwr-stromzaehler-esp32-eth01.script): script for the grid meter and gas after moving to the ESP32-ETH01.
- [`homeassistant/mqtt-sensors.yaml`](homeassistant/mqtt-sensors.yaml): MQTT sensors for Home Assistant.
- [`docs/umbau-esp32-eth01.md`](docs/umbau-esp32-eth01.md): detailed conversion guide (German).
- [`docs/anschlussplan-hwr.html`](docs/anschlussplan-hwr.html): wiring plan for the utility room reader as an HTML page with diagram and checklist (German; download and open in a browser).

## Security

This repository is public. API keys, MQTT passwords and pvoutput.org keys do not belong in the repo. The example scripts therefore contain placeholders.
