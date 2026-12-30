# Changelog

All notable changes to `OBD2-firmware` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **K-Line Fast-Init ECU Simulator (`ecu_simulator`)**: Strip leading `0x00` break bytes produced by the `25 ms` Fast-Init LOW pulse at `10,400 baud` and wait briefly (`80 ms`) for a following `StartCommunication` frame before falling back to 5-baud slow-init draining.

### Verified
- **Dual-Board Mirror Bench (`COM9` ECU ↔ `COM8` Scanner, `J1` + `12.0 V` / `118 mA`)**:
  - Verified `vbat` parity across harness (`1251 mV` ECU vs `1250 mV` Scanner).
  - Verified `500 kbps` CAN `can pong` / `can ping` (`0x7DF -> 0x7E8: 06 41 00 BF`, `ESP_OK`).
  - Verified end-to-end OBD-II over CAN (`sim start can` + `proto`/`ATSP0`): auto-detected `ISO 15765-4 (CAN 11/500) (6)` with NVS cache recall, read `0100`, dynamic `010C`/`0105`/`010D` (`850 -> 3200 RPM`, `88 -> 95 C`, `0 -> 90 km/h`), multi-frame ISO-TP `0902` VIN (`1G1JC5444R7252367`), and injected DTC `P0301` (`03` -> `43 01 03 01`).

## [0.4.3] - 2026-12-30

### Fixed
- **PSRAM Configuration (`sdkconfig.defaults`, `sdkconfig.virtual_bench`)**: Switched `sdkconfig.defaults` to `CONFIG_SPIRAM_MODE_QUAD=y` for the `ESP32-S3-WROOM-1-N16R2` PCB (2 MB Quad SPI PSRAM) while keeping `CONFIG_SPIRAM_MODE_OCT=y` in `sdkconfig.virtual_bench` for LilyGO T-Display S3 (`N16R8`).
- **USB-Only Threshold (`power_mgmt`)**: Raised `POWER_THRESH_USB_ONLY_MV` from `2800` to `5500 mV` to account for ~4.3 V backfeed from `+5V` USB onto `+12V_PROT` (`462 mV` measured across `TP3`–`TP9`), preventing false `CRITICAL_LOW` warnings and 10-minute auto-sleep during USB-only bench debugging.
- **K-Line Fast-Init & `P4` Timing (`kline_driver`, `cli_commands`)**: Replaced `esp_rom_delay_us()` (which ran ~2.4x too fast at `240 MHz`, producing a `10.50 ms` Fast-Init pulse instead of `25 ms`) with an exact `esp_timer_get_time()` microsecond busy-wait loop; added `kline_drv_deinit()` and pre-set `IO5` output latch HIGH before `gpio_config()` to eliminate the `95 us` LOW glitch.

### Added
- **Repository Hygiene & Quick Bring-Up Docs**: Added `SECURITY.md`, `CONTRIBUTING.md`, `.github/dependabot.yml` (`github-actions` + `uv`), and a quick USB-only board test guide in `bringup.md`.

### Verified
- **Single-Board Hardware Bring-Up (`ESP32-S3-WROOM-1-N16R2`, `COM8`)**:
  - Booted Standard Hardware profile (`Flash: 16 MB`, `PSRAM: 2 MB Quad SPI`) and verified `LED1` (`IO2`) `breath` PWM and `SOS` overvoltage patterns visually.
  - Verified full `power_mgmt` state sweep on lab PSU (`H3`, `56 mA` idle at `12.0 V`): USB-only (`4.17 V`, `USB_ONLY`, auto-sleep disarmed), `10.0 V` (`9.70 V`, `CRITICAL_LOW`, auto-sleep armed), `12.0 V` (`11.73 V`, `CRITICAL_LOW`, auto-sleep armed), `12.6 V` (`12.35 V`, `RESTING`, auto-sleep armed), `14.1 V` (`13.87 V`, `ENGINE_RUNNING`, auto-sleep disarmed), and `16.1 V` (`15.95 V`, `OVERVOLTAGE`, `LED1` `SOS`).
  - Verified K-Line echo (`JP2` closed: `81 10 F1 81 -> ECHO OK` at `10,400 baud`), Fast-Init pulse trigger on `IO5`, and TWAI `500 kbps` TX startup (`0x7DF`, expected ACK timeout in single-board mode).
  - Verified 10-minute auto-sleep (`10.0 V` `CRITICAL_LOW` -> `2 mA` / `0 W` Deep Sleep draw on lab PSU), automatic `VBAT_SENSE > 13.2 V` wake-up (`14.0 V` -> `13.76 V`, `Wake cause: 4` `ESP_SLEEP_WAKEUP_TIMER`, `52 mA` / `0.7 W`, `LED1` resumed `breath`), and `ext1` GPIO LOW wake-up on `H1`/`H2` (`Wake cause: 3` `ESP_SLEEP_WAKEUP_EXT1`).
  - Verified BLE 5.0 advertising and GATT UART (`OBD2-ELM327`, `0xFFF0`/`0xFFE0`, `RSSI -51 dBm`, `MTU 256`, `ATI`/`ATRV`/`AT+VER` OK).
  - Verified Wi-Fi SoftAP (`OBD2-Scanner`) and embedded HTTP Web UI (`http://192.168.42.1/`).
- **FX2LP Logic Analyzer Captures (`H1` / `H2`, `3.3V`)**:
  - `kline echo` (`1 MHz`, `H1`): decoded `TX: 81 10 F1 81` / `RX: 81 10 F1 81` (`96-97 us`/bit at `10,400 baud`, `U3` echo delay `5-7 us`).
  - `kline pulse` (`1 MHz`, `H1`, post-fix): `KLINE_TX = 25.004 ms`, `KLINE_RX = 25.005 ms` (`25 +- 1 ms`, zero glitches).
  - `can ping 500` (`2 MHz`, `H2`): `20,076` edges on `TWAI_TX` echoed on `TWAI_RX` with exact `2 us`/bit (`500 kbps`) spacing (`4, 28, 24, 48` samples).

## [0.4.2] - 2026-11-18

### Fixed
- **Car Scanner BLE Compatibility (`comm_ble`, `elm327_emu`, `ecu_simulator`)**: Advertised `0xFFF0`/`0xFFE0` 16-bit service UUIDs in BLE advertising packets, added `ATAL`, `ATD0`/`ATD1`, and `ATM0`/`ATM1` commands, fixed `ATH1` CAN single-frame PCI length byte + `ATS0` header spacing, and implemented `0120`/`0140` supported-PID bitmasks.
- **SoftAP Subnet Conflict (`comm_wifi`)**: Moved SoftAP static IP from `192.168.0.10` to `192.168.42.1/24` (`COMM_WIFI_AP_IP`) to avoid conflicts with `192.168.0.x` home/router networks.

### Added
- **Dev-PC Hardware-In-the-Loop Suite (`tests_hil/`)**: Added `tests_hil/test_hil_vbench.py` (USB-C CDC CLI, BLE advertising + Car Scanner sequence, and conditional Wi-Fi TCP/HTTP checks) and documented the `tests_hil/` regression gate in `AGENTS.md` (Section 9) plus `VIRTUAL_BENCH` ELM RX/TX wire logs in `main/app_main.c`.

## [0.4.1] - 2026-11-18

### Fixed
- **Physical Bus Routing (`main/app_main.c`)**: Guarded the in-memory `ecu_sim_handle_request()` shortcut behind `#ifdef CONFIG_OBD2_VIRTUAL_BENCH` so Standard Hardware builds route ELM327 requests over physical CAN (`twai_driver` / `isotp`) and K-Line (`kline_driver` / `kwp2000`) via `obd2_autodetect_run()`.
- **K-Line ECU Simulator & Driver (`kline_driver`, `ecu_simulator`)**: Split `kline_drv_send_recv()` into dedicated `kline_drv_send()` and `kline_drv_recv()` primitives (eliminating `NULL` argument errors and TWDT starvation), and added 5-baud/Fast-Init wakeup plus ISO 9141-2/KWP2000 responder framing.
- **Wi-Fi, HTTP & OTA Hardening (`comm_wifi`, `sdkconfig.*`)**: Added constant-time authentication on `POST /config`, `/ota`, and `/factory-reset`, removed plaintext passwords from `GET /`, added HTML escaping against Stored XSS, blocked `/ota` when `V_BAT < 11.8 V`, bound TCP `:35000` exclusively to `192.168.0.10`, removed `WIFI_AUTH_OPEN` fallback, enabled `partitions_ota.csv` + app rollback in both build profiles, and heap-allocated the `GET /` HTML buffer (`3072 B`).
- **BLE & Diagnostic Security Gating (`comm_ble`, `elm327_emu`, `obd2_stack`, `kwp2000`)**: Enforced encrypted GATT writes when required, added `AT+EXT` passkey / `AT+FACTORY` confirmation, and blocked state-modifying SIDs (`0x11`, `0x28`, `0x2E`, `0x2F`, `0x30`, `0x3B`, `0x3D`, `0x85`) when `extended_unlocked == false`.
- **Concurrency, Power Management & Runtime Hooks**: Protected `s_sim`, `s_client_sock`, and 64-bit `s_last_activity_us` with FreeRTOS mutexes; wired `power_mgmt_notify_activity()` on wireless/OTA traffic, `twai_drv_check_and_recover()` + `LED1` state patterns, periodic Deep Sleep `VBAT_SENSE > 13.2 V` wake-up, `TRANSPORT_ID_USB` passthrough, and active `AT+SNIFF`/`ATMA`/CAN filter handling.
- **CLI & Codec Validation**: Fixed `PID 0x42` scaling/docstring in `obd2_codec` and added `strtol`/`strtoul` `endptr` validation in `main/cli_commands.c`.

### Added
- **Host Unit & Fuzzing Tests**: Added `tests/test_autodetect.py`, 4-byte KWP framing tests, ELM327 parser fuzzing, and ECU simulator DTC/PID boundary tests (`30` tests total).
- **CI & Code Formatting**: Added `.clang-format` and updated `.github/workflows/ci.yml` to run `clang-format --dry-run --Werror`, `uvx ruff check tests/ scripts/`, and build both `sdkconfig.defaults` and `sdkconfig.virtual_bench`.

### Changed
- **Documentation Standardization**: Enforced English-only documentation in `AGENTS.md` (Section 7) and translated `bringup.md` and `todo.md` completely into English.

## [0.4.0] - 2026-11-17

### Added
- **Dual-OTA Partition Table & T-Display S3 Scenarios (`partitions_ota.csv`, `virtual_bench_ui`)**: Added dual-OTA partition layout, T-Display S3 physical button scenarios, bench-safe `power_mgmt`, and PID benchmarks.
- **Phase 6 Validation Harnesses**: Added `bleak` BLE black-box test, BLE/Wi-Fi arbitration, HTTP/OTA validator, and Car Scanner sequence tests.
- **CI/Test Discovery**: Restricted `pytest` discovery to `tests/` via `pyproject.toml` and expanded `README.md` documentation.

## [0.3.0] - 2026-11-16

### Added
- **LilyGO TTGO T-Display S3 Virtual Bench (`CONFIG_OBD2_VIRTUAL_BENCH`)**: Kconfig option (`main/Kconfig.projbuild`) and build profile (`sdkconfig.virtual_bench`) that disable conflicting physical CAN/K-Line/ADC/LED GPIOs, simulate `V_BAT` (`bsp_vbat_set_sim_mv` + CLI `sim vbat <mv>`), and route `elm327_emu` to the in-memory `ecu_simulator`.
- **ST7789 TFT Status Display (`components/virtual_bench_ui`)**: `esp_lcd` 8-bit i8080 (`320x170`) live dashboard displaying active transport (`BLE`/`WIFI`/`USB`/`IDLE`), simulated `RPM`, speed, coolant temperature, `V_BAT`, DTC count, and last `AT`/OBD command.
- **Black-Box Wireless Test Script (`scripts/vbench_blackbox_test.py`)**: automated TCP/BLE validation harness for `VIRTUAL_BENCH`.

## [0.2.0] - 2026-11-15

### Added
- **Unified Transport Stream (`components/transport_stream`)**: static FreeRTOS ring buffers (`esp_ringbuf`) with zero dynamic allocation on hot paths and single-active-transport lock (`USB`, `BLE`, `Wi-Fi`).
- **ELM327 v1.5 Emulator (`components/elm327_emu`)**: pure-C99 AT & OBD parser (`ATZ`, `ATI`, `ATWS`, `ATD`, `ATPC`, `ATE/L/S/H`, `ATRV`, `ATSP/DP/DPN`, `ATAT/ST`, `ATSH/CRA/CF/CM`, `ATCAF/FCSH/FCSD/FCSM`, `ATMA`, `ATSI/FI`), ISO-TP `0:`/`1:` multi-line formatting, and extended mode (`AT+EXT=1/0`, `AT+SNIFF=1/0`, `AT+STATS`, `AT+FACTORY`, SLCAN frame formatter).
- **ECU Simulator (`components/ecu_simulator`)**: pure-C99 OBD-II/UDS responder (`Mode 01/02/03/04/09`, UDS `0x10`, `0x22`, `0x2E`, `0x19`, `0x14`), physical CAN (`500 kbps` cyclic `0x280`/`0x316` + `0x7E8`) and K-Line (`10,400 baud`) bus responder (`MODE_ECU_SIMULATOR`), plus `sim` CLI commands (`status`, `rpm`, `speed`, `coolant`, `dtc`, `clear`, `start`, `stop`).
- **BLE 5.0 GATT Server (`components/comm_ble`)**: NimBLE UART service `0xFFF0` (`0xFFF1` Notify / `0xFFF2` Write) + alias `0xFFE0`/`0xFFE1`, NVS-configurable name (`OBD2-ELM327`), bonding, and MTU exchange.
- **Wi-Fi SoftAP/STA, TCP Server & OTA (`components/comm_wifi`)**: SoftAP `192.168.0.10` + ELM327 TCP server on port `35000`, optional `AP+STA` mode via NVS, HTTP web configuration page (port `80`), OTA firmware upload (`/ota`), and NVS factory reset (`/factory-reset`).
- **CAN/TWAI, ISO-TP, K-Line & OBD-II/KWP2000 Stacks**: `twai_driver`, pure-C `isotp` (11-bit/29-bit), `kline_driver` (5-baud & Fast-Init), `obd2_stack` (`ATSP0` auto-detect & codecs), `kwp2000`, and `power_mgmt` (`VBAT` ADC telemetry, Deep Sleep, TWDT).
- **Host Tests & CI/Release**: 23 `pytest` unit/loopback tests (`tests/test_isotp.py`, `tests/test_phase4_protocols.py`, `tests/test_phase5_elm327_ecusim.py`), `ruff` lint job in `.github/workflows/ci.yml`, and `.github/workflows/release.yml` for `v*` tag binary releases.

## [0.1.0] - 2026-11-08

### Added
- Initial ESP-IDF `v5.5.6` project skeleton for `ESP32-S3-WROOM-1`, BSP (`components/bsp`), `MODE_BRINGUP` USB-C CLI, and GitHub Actions CI.
