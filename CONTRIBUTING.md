# Contributing to OBD2-firmware

Thank you for contributing! This guide covers environment setup, build profiles, validation checks, and repository conventions.

## 1. Scope & Hardware Contract

- This repository contains **embedded firmware and host tooling only**. Schematics, PCB layout, BOM, and electrical specs live in [nitrogene/OBD2](https://github.com/nitrogene/OBD2).
- Never invent or alter GPIO pinouts, voltage divider ratios (`VBAT_SENSE` `100 kΩ` / `12 kΩ`), transceiver constraints (`U2` TJA1051T, `U3` L9637D), or jumper roles (`JP1`, `JP2`). Cross-check against [`README.md`](README.md) and `OBD2/documents/software.md`.
- See [`SECURITY.md`](SECURITY.md) for automotive safety rules and private vulnerability reporting.

## 2. Development Setup

- **ESP-IDF `v5.2+` (CI uses `v5.5.6`)** for target `esp32s3`.
- **[`uv`](https://docs.astral.sh/uv/getting-started/installation/) (Python `>= 3.11`)** — run all Python commands and tests via `uv run` or `uvx` (do not invoke bare `python`).
- Install host test dependencies once:
  ```powershell
  uv sync
  ```

## 3. Building Both Firmware Profiles

Changes to shared components must compile cleanly for **both** hardware profiles:

| Profile | Target | PSRAM Mode | Build Command |
| :--- | :--- | :--- | :--- |
| **Standard Hardware** | Custom `ESP32-S3-WROOM-1-N16R2` PCB | 2 MB Quad SPI | `idf.py set-target esp32s3 && idf.py build` |
| **Virtual Bench (`VIRTUAL_BENCH`)** | LilyGO TTGO T-Display S3 (`N16R8`) | 8 MB Octal SPI | `idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.virtual_bench" -B build_vbench build` |

## 4. Local Validation (Matches CI)

Run these checks before opening a Pull Request:

```powershell
# C/H formatting check
uvx clang-format --dry-run --Werror (Get-ChildItem -Path main,components -Recurse -Include *.c,*.h | Select-Object -ExpandProperty FullName)

# Python lint
uvx ruff check tests/ scripts/

# Pure-C host unit tests
uv run pytest -v
```

### Hardware-In-the-Loop (`tests_hil/`)
- `tests_hil/` is **local-only** and must not run in GitHub Actions CI.
- Run it on demand when changing `comm_ble`, `comm_wifi`, `transport_stream`, `elm327_emu`, `ecu_simulator`, `virtual_bench_ui`, `main/app_main.c`, `main/cli_commands.c`, or before tagging `v*`.
- Skip it for docs-only, CI-only, host-test-only, or isolated physical-bus driver (`twai_driver`, `kline_driver`, `kwp2000`) changes.

## 5. Coding & Architecture Standards

- Keep firmware modular under `components/`, with hardware pin definitions isolated in `components/bsp/`.
- Guard in-memory simulator shortcuts strictly behind `#ifdef CONFIG_OBD2_VIRTUAL_BENCH` so Standard Hardware builds route to physical CAN/K-Line drivers.
- Check `esp_err_t` return values explicitly, avoid blocking delays in high-priority FreeRTOS tasks, and include a fallback `vTaskDelay()` on immediate driver errors to avoid `TWDT` starvation.
- Protect shared cross-task state (including 64-bit timestamps on 32-bit Xtensa LX7) with a FreeRTOS mutex or `portMUX_TYPE` critical section.
- Respect all security and diagnostic gating rules documented in [`AGENTS.md`](AGENTS.md) and [`SECURITY.md`](SECURITY.md).
- Write all code comments, docstrings, commit messages, and documentation in **English**. Avoid LaTeX for pins, components, or simple values (use inline code such as `IO1`, `100 kΩ`, `3.3V`, `500 kbps`).

## 6. Documentation Governance

- **`README.md`:** High-level current functional contract (features, pinout, commands, security guarantees, build/test commands). Update only when external behavior changes.
- **`todo.md`:** Active backlog of open tasks (`- [ ]`) and pending bench validations.
- **`CHANGELOG.md`:** Historical release/change record following Keep a Changelog / SemVer.
- **`android.md`:** Update whenever BLE/Wi-Fi transports, `AT` commands, or protocol framing change.

## 7. Pull Requests

1. Branch from `main` with a focused change set.
2. Verify both firmware builds, host tests, `ruff`, and `clang-format`.
3. Fill out the checklist in [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).
4. Note any hardware or bench tests you ran (or explicitly state if none were connected).

## 8. License

By contributing, you agree that your contributions will be licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
