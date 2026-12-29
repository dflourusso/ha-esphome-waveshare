# DFLTech ESPHome Waveshare 8DI-8RO

ESPHome firmware for the **Waveshare ESP32-S3-POE-ETH-8DI-8RO** and **ESP32-S3-ETH-8DI-8RO**. The same binary works on both; PoE only changes how the board is powered.

Distributed as **product firmware**: flash once over USB-C, connect Ethernet, adopt in Home Assistant. No per-site YAML and no Device Builder.

Hardware reference: [ESPHome device page](https://devices.esphome.io/devices/waveshare-esp32-s3-eth-8di-8ro/).

## Hardware

- MCU: ESP32-S3-WROOM-1U-N16R8, 16 MB flash, 8 MB octal PSRAM
- 8 relays COM/NO/NC via TCA9554 at I2C `0x20` (≤10 A 250 VAC / 30 VDC)
- 8 isolated digital inputs on GPIO4–GPIO11
- Ethernet W5500
- PoE 802.3af on the POE version; also 7–36 V or USB-C
- BOOT on GPIO0, RGB LED on GPIO38, buzzer on GPIO46, RTC PCF85063
- Isolated RS485 on GPIO17/GPIO18 (wired in firmware, no Modbus devices in this version)

This firmware uses **Ethernet only**. Wi-Fi is not enabled, and there is no captive portal.

## Dry-contact inputs

Each push button or dry contact closes the circuit between **DIx** and the isolated **DGND**.

- Input 1: `DI1` + `DGND`
- Input 2: `DI2` + `DGND`
- Continue through `DI8`
- All inputs can share the same `DGND`
- Leave the input **COM** terminal unused in dry-contact mode
- A contact between **COM** and **DIx** does not trigger a dry-contact input
- Use the input-side `DGND`, not ESP32 GND, relay COM, or protective earth

Active sensors, 5–36 V:

- NPN: input **COM** to positive
- PNP: input **COM** to negative

Keep relay load terminals disconnected until the firmware is verified.

Door contacts, wired presence sensors with a dry-contact relay, limit switches, and momentary push buttons all use the same **DIx + DGND** wiring.

## Local modes

Each input and each relay has a config select on the device page. The choice is stored on the board, survives reboot, and keeps working if Home Assistant is offline. Factory reset restores the defaults.

**DI 1–8 Mode** (default **Toggle**):

- **Toggle**: a press of `DI n` inverts `Relay n` on the board. Release does nothing to the relay. `DI n` still follows the contact in Home Assistant. Use this for a momentary push button.
- **Sensor**: `DI n` is on while the contact is closed and off when it opens. The matching relay does not move. Use this for a door, presence sensor, or any maintained contact.

Do not leave a door or presence sensor on **Toggle**. Each open or close would invert the relay.

**Relay 1–8 Power-on** (default **Always Off**):

- **Always Off**: after power loss or restart the relay starts off. Use this for a pump, contactor, heater, or any load that must not restart by itself.
- **Restore**: after power loss or restart the relay returns to its last state. Use this for a light.

Home Assistant can still turn every relay on and off in either mode.

## Home Assistant entities

| Entity | Purpose |
|--------|---------|
| Relay 1–8 | Relay outputs |
| Relay 1–8 Power-on | Boot state: **Always Off** or **Restore** |
| DI 1–8 | Digital inputs |
| DI 1–8 Mode | **Toggle** or **Sensor** of the matching relay |
| Status | Connected to Home Assistant |
| IP Address / MAC Address / DNS Address | Ethernet diagnostics |
| Internal Temperature | ESP32-S3 chip temperature |
| Uptime / ESPHome Version / Reset Reason | Diagnostics |
| RGB LED | On-board WS2812 |
| Firmware | HTTP OTA update entity |
| Restart / Safe Mode / Factory Reset | Maintenance |
| Check for Updates | Re-reads the OTA manifest; does not install by itself |

Home Assistant can also call the `rtttl_play` action to sound the buzzer.

## API encryption

The factory firmware enables API encryption **without** a key in the YAML:

```yaml
api:
  encryption:
```

Home Assistant **2026.8 or newer** generates a unique key when the device is adopted. Do not put a shared key in this public repository.

A factory reset clears that key. The next Home Assistant generates a new one.

## End users

### Install firmware (first time)

1. Download the latest `*.factory.bin` from [GitHub Releases](https://github.com/dflourusso/ha-esphome-waveshare/releases), **or** use the browser installer at [dflourusso.github.io/ha-esphome-waveshare](https://dflourusso.github.io/ha-esphome-waveshare/) (Chrome/Edge, USB-C connected).
2. If the browser flasher cannot connect, hold **BOOT**, plug in USB-C, then release **BOOT**, and try again.
3. Connect Ethernet. Use PoE if the switch provides 802.3af; otherwise power from USB-C or 7–36 V and use RJ45 for data only.
4. In Home Assistant, add the device via **Settings → Devices & services → ESPHome** (`dfltech-8di-8ro-XXXXXX.local`).

There is no Wi-Fi captive portal. The board gets its address by DHCP on Ethernet.

### OTA updates

When a new version is published, Home Assistant shows a **Firmware** update on the device. Install from the device page or **Settings → Updates**. **Check for Updates** only refreshes the manifest.

OTA manifest: `https://dflourusso.github.io/ha-esphome-waveshare/firmware/manifest.json`

### Factory reset

Hold **BOOT** (GPIO0) for **10 seconds**, then release. You can also press **Factory Reset** on the device page. This clears stored preferences, including the API encryption key.

### Device naming

Each board gets a unique hostname (`dfltech-8di-8ro-aabbcc`) from its MAC address. After adoption, rename the device, relays, and inputs in Home Assistant to match the real circuits.

## Client handoff

1. Factory-reset the bench board so the home Home Assistant key is erased.
2. Keep the same factory firmware, or flash the same `factory.bin` again.
3. Connect Ethernet/PoE on the client network.
4. Adopt the device in the client Home Assistant. That installation generates a new API key.
5. Rename the device, relays, and inputs. Set **DI n Mode** and **Relay n Power-on** for the real loads. Automations stay in the client Home Assistant.

The firmware stays generic. Do not copy YAML per client.

## Developers

### Project layout

```
ha-esphome-waveshare/
├── dfltech-waveshare-8di-8ro.yaml          # Core device logic
├── relay.yaml                              # One relay package
├── input.yaml                              # One digital-input package
├── dfltech-waveshare-8di-8ro.factory.yaml  # Distribution build (HTTP OTA + Firmware)
├── dfltech-waveshare-8di-8ro.dev.yaml      # Local bench overlay
├── secrets.template.yaml                   # Optional local secrets template
├── static/                                 # GitHub Pages installer site
└── .github/workflows/                      # CI, release, and Pages deploy
```

### Local compile

**Factory image (what you ship):**

```bash
docker run --rm -v "$PWD:/config" ghcr.io/esphome/esphome compile dfltech-waveshare-8di-8ro.factory.yaml
```

Or with ESPHome installed locally: `esphome compile dfltech-waveshare-8di-8ro.factory.yaml`

**Dev build:**

```bash
docker run --rm -v "$PWD:/config" ghcr.io/esphome/esphome compile dfltech-waveshare-8di-8ro.dev.yaml
```

### Publish a release

Do **not** bump `esphome.project.version` in YAML. Factory builds keep `version: dev`; the release workflow replaces that with the version you type in.

1. Go to **Actions → Release Firmware → Run workflow**.
2. Enter a version (e.g. `1.0.0`) and optional release notes.
3. The workflow writes that version into the factory YAML, builds firmware, creates a GitHub Release with `.factory.bin` / `.ota.bin`, and deploys GitHub Pages with the OTA manifest.

### Flashing on macOS

Docker cannot pass USB serial reliably on macOS. Compile in Docker, then flash via:

- [ESPHome Web](https://web.esphome.io) — upload `firmware.bin` over USB-C
- Browser installer on the GitHub Pages site (Chrome/Edge)

## Troubleshooting

**Flasher cannot open the port** — Use a data-capable USB-C cable. Hold **BOOT**, plug in USB, release **BOOT**, then retry.

**Device does not appear in Home Assistant** — Confirm Ethernet link LEDs, DHCP, and that Home Assistant is 2026.8 or newer. The hostname is `dfltech-8di-8ro-XXXXXX.local`.

**Input does not turn on** — Jumper `DIx` to `DGND`. Do not use input `COM` for dry contacts.

**Button does not toggle the relay** — Set **DI n Mode** to **Toggle**. After a firmware update, a board that already saved **Sensor** keeps that choice until you change it or factory-reset.

**Relay does not come back after power loss** — Set **Relay n Power-on** to **Restore**. The default is **Always Off**.

**OTA check fails** — Ensure GitHub Pages is deployed after a release and the device can reach the internet.
