# Security Policy

## Supported Versions

Only the latest release line receives security fixes:

| Version | Supported |
| :--- | :---: |
| `0.4.x` (`main`) | Yes |
| `< 0.4.0` | No |

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Please report security issues privately using **GitHub Security Advisories**:
[Report a vulnerability](https://github.com/nitrogene/OBD2-firmware/security/advisories/new)

Include as much of the following as practical:
- Affected component, build profile (`Standard Hardware` or `VIRTUAL_BENCH`), and firmware version/commit.
- Reproduction steps, proof of concept, or packet/serial capture (with sensitive credentials redacted).
- Potential impact (wireless takeover, unauthorized vehicle diagnostic writes, crash/DoS, or electrical/safety hazard).

This is a community-maintained open-source project. We aim to acknowledge reports within a few days and coordinate a fix before public disclosure.

## Security Scope

The following firmware surfaces are in scope:

- **Wi-Fi, HTTP Config & Wireless OTA (`components/comm_wifi`):**
  - Authentication on state-mutating endpoints (`POST /config`, `POST /ota`, `POST /factory-reset`).
  - Prevention of plaintext password disclosure and Stored XSS on `GET /`.
  - SoftAP WPA2-PSK enforcement (no silent `WIFI_AUTH_OPEN` fallback) and binding of diagnostic TCP `:35000` to the SoftAP interface (`192.168.42.1`).
  - Battery voltage gating on `POST /ota` (rejecting flashing when `V_BAT < 11.8 V` or `> 15.5 V`) and dual-OTA rollback (`partitions_ota.csv`).
- **BLE GATT & Transport Arbitration (`components/comm_ble`, `components/transport_stream`):**
  - Link encryption enforcement when secure bonding is enabled.
  - Single-active-transport locking and disconnect/timeout cleanup.
- **ELM327, OBD-II & KWP2000 Diagnostic Gating (`components/elm327_emu`, `components/obd2_stack`, `components/kwp2000`):**
  - Passkey/confirmation requirements for `AT+EXT` and `AT+FACTORY`.
  - Blocking of state-modifying, actuator, memory-write, and reset SIDs (`0x11`, `0x27`, `0x28`, `0x2E`, `0x2F`, `0x30`, `0x31`, `0x34`–`0x37`, `0x3B`, `0x3D`, `0x85`) while `extended_unlocked == false`.

## Physical & Automotive Safety

This firmware interacts with live 12V passenger-vehicle electronics. Out-of-bounds commands or improper wiring can damage hardware or interfere with vehicle systems:

- **12V scope only:** Never connect to 24V commercial systems.
- **3.3V logic limits:** `ESP32-S3-WROOM-1` GPIOs are not 5V tolerant (`Vmax = 3.6 V`).
- **Anti-backfeeding wiring order:** Always connect `GND` and `+12V` (`H3` or `J1`) before connecting `CANH`, `CANL`, or `K_LINE`.
- **In-vehicle USB-C isolation:** When connected to a live vehicle via `J2`, run the host laptop strictly on battery (never on AC mains earth).
