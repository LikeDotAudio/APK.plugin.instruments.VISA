# Contracts: INSTRUMENTS

← [Repo README](../../README.md)

Each family repository has its own contracts page. This page lists the contracts of the parent.

## Files

| File | Contract | Kept at |
|---|---|---|
| `manifest.json` | one entry for each family: `tab`, optional `groups[]`, `bim` | `_komand/generate_device_apis.py:159`, `_komand/schemas/manifest.schema.json` |
| `families.json` | `version`, `prefix`, `legacy_prefixes`, `families{name: folder}` | `_komand/generate_device_apis.py:50` |
| `_komand/knownDevices.json` | model → `manufacturer`, `type`, `notes`, `commands` (table path) | `_komand/known_devices.rs:8` |
| `_komand/declared.json` | `schemaVersion`, `declarations{locator: model, tag, declared_by, declared_at, note, network, confirmed_by, confirmed_at}` | `_komand/known_devices.rs:13` |
| `_komand/ports.json`, `retired_ports.json` | port allocation and ports that left | `_komand/generate_device_apis.py:115` |
| `_komand/baselines/<Family>.json`, `donors.json` | baseline commands for Counter, DAQ, SMU, VNA; donor model for other families | `_komand/schemas/baseline.schema.json` |
| `_komand/schemas/*.schema.json` | JSON Schema for each format | `_komand/schema_check.py` |
| `_komand/monitor.json`, `komands.cad.json`, `komands.dxf` | drawing and monitor data | `_komand/` |
| `_datasets/spectrum_presets.json` | named spectrum spans | `_datasets/` |

## Rust crate

`apkaudio-known-devices` exports `KNOWN_DEVICES_JSON` (`_komand/known_devices.rs:8`) and `DECLARED_JSON` (`_komand/known_devices.rs:13`). PLUGIN.VISA names it by git revision.

## Command line

| Command | Effect |
|---|---|
| `generate_device_apis.py [--check]` | write or check each `api.json` and `ports.json` |
| `family_sdk_docs.py [--check] [Family …]` | write or check family READMEs and SDK pages |
| `expand_selectors.py [--check]` | keep one SET for each option beside each selector |
| `sort_komands.py [--check]` | order each table |
| `scpi_paths.py [--check] [--json] [--notes]` | check each SCPI header against the tree of the model |
| `check_grab.py --check [--json]` | state the GRAB of each model |
| `compile_grab.py [--from …] [--url …]` | bench evidence → `<Model>.qualified.json` |
| `qualify_grab.py [--broker host:port] [--model M]` | run GRAB on real units |
| `check.sh` | all checks and `cargo test` |

## Ports

`15000 + family index * 100 + model index` (`_komand/generate_device_apis.py:115`). The range in use is 15000 to 16303. The ports are addresses in the specification.

## Service routes and topics

Each model `api.json` names: HTTP `/api/instrument/<Family>/<Model>`, WebSocket `/ws/instrument/<Family>/<Model>`, a Unix socket under `/run/apk/instruments/`, and these topics.

- `APK.audio/Gui/Komands/<Family>/<Command>`: a command in.
- `APK.audio/System/Protocols/visa/Device/<Family>/<Model>/<Dev>/Reading/<command>`: a reading out, retained.
- `APK.audio/System/Gui/Panels/<device>`: a stamped panel, retained.

## Readers of this library

- NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the folder into their images.
- AUDIO.komand reads `.komand` tables from `KOMAND_REPO_PATH`.
- DATABASE.server.BIM generates panels and command tables into the family folders.

## External standards

- SCPI-99 header paths and short forms.
- IEEE 488.2 common commands and response separators.
- VISA resource strings.
- JSON Schema draft 2020-12 (a subset).
