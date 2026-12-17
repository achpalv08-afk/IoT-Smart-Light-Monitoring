# IoT-Based Smart Light Intensity Monitoring System

A beginner-friendly IoT capstone using an ESP32, a photoresistor (LDR), Wi-Fi,
HTTPS and the ThingSpeak cloud dashboard.

## System flow

LDR sensor -> ESP32 ADC (GPIO34) -> Wi-Fi -> HTTPS POST -> ThingSpeak channel
-> Private View charts -> user.

## Hardware / simulation

- ESP32 DevKit V1
- Wokwi Photoresistor Sensor
- Wokwi simulator (no physical hardware required for the simulation)
- ThingSpeak account and channel

## Wokwi wiring

| Photoresistor Sensor pin | ESP32 pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| AO | GPIO34 (D34) |

The Wokwi photoresistor module provides an analog output; no external resistor
is required for this module.

Open https://wokwi.com/, create an ESP32 project, and copy `wokwi/diagram.json`
into the project's `diagram.json`. Copy `firmware/sketch.ino` into the sketch.

## ThingSpeak setup

Create a channel named `Smart Light Monitoring System` and enable:

| Field | Name | Meaning |
|---|---|---|
| 1 | Light Sensor Raw Value | ESP32 ADC reading (0-4095) |
| 2 | Light Percentage | Scaled ADC value (0-100%) |
| 3 | Device Status | `1` indicates a successful upload attempt was reported |

Copy the channel's **Write API Key**. Do not share it publicly.

## Configure credentials

1. Copy `firmware/secrets.example.h` to `firmware/secrets.h`.
2. Keep the Wi-Fi values as `Wokwi-GUEST` and an empty password when using
   the standard Wokwi guest network.
3. Replace `YOUR_WRITE_API_KEY` with your own ThingSpeak Write API Key.
4. `firmware/secrets.h` is excluded by `.gitignore`; do not commit it.

For Wokwi, ensure the `secrets.h` file is included in the project editor.
For GitHub, commit only `secrets.example.h`, never your real `secrets.h`.

## Firmware behavior

- Samples the LDR every 1 second.
- Uploads to ThingSpeak every 20 seconds.
- Uses `millis()` scheduling; there is no `delay()` in the main loop.
- Retries Wi-Fi connection periodically.
- Checks the HTTP status and ThingSpeak entry ID.
- Sends updates using HTTPS.

**TLS note:** `secureClient.setInsecure()` is included only to simplify the
Wokwi demonstration. It encrypts traffic but does not validate the server's
identity. Before physical deployment, replace it with CA certificate
validation (`setCACert(...)`) and use a secure credential provisioning method.

## Run and verify

1. Start the Wokwi simulation.
2. Open Serial Monitor at 115200 baud.
3. Wait for Wi-Fi to connect.
4. Confirm a positive ThingSpeak entry ID is printed.
5. Open the channel's Private View and check that entries/plots appear.
6. Change the photoresistor's light level and observe subsequent readings.

ThingSpeak's free service generally enforces a minimum 15-second update
interval; this project uses 20 seconds.

## Troubleshooting

- **Channel remains empty:** check the Write API Key belongs to the channel
  being viewed and that Fields 1-3 are enabled.
- **ThingSpeak response is 0:** check the API key, field configuration and
  update interval.
- **Wi-Fi does not connect:** use `Wokwi-GUEST` with an empty password.
- **Compile error for secrets.h:** create it from `secrets.example.h`.
- **No chart visible:** first confirm the channel has entries; then add field
  visualizations in Private View.

## Repository structure

- `firmware/`: ESP32 sketch and credential template
- `wokwi/`: simulation circuit diagram
- `dashboard/`: ThingSpeak dashboard setup notes
- `documentation/`: architecture, test plan and design notes
- `outputs/`: illustrative sample serial output and dashboard preview

