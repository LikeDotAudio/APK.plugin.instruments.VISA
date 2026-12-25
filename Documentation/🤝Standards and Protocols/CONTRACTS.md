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
| `generate_device_apis.py [--check]` | write or check each `api.json` and `ports.json` (`_komand/generate_device_apis.py:689`) |
| `family_sdk_docs.py [--check] [Family …]` | write or check family READMEs and SDK pages |
| `expand_selectors.py [--check]` | keep one SET for each option beside each selector |
| `sort_komands.py [--check]` | order each table |
| `scpi_paths.py [--check] [--json] [--notes]` | check each SCPI header against the tree of the model |
| `check_grab.py [--check] [--json]` | state the GRAB of each model: `qualified`, `compiled` or `none`; `--check` exits 1 on evidence that was never compiled |
| `compile_grab.py [--from file \| --url URL]` | bench evidence → `<Model>.qualified.json`; default URL `http://localhost:8080/api/os/captures/qualified` (`_komand/compile_grab.py:100`) |
| `qualify_grab.py [--broker host:port] [--model M]` | run GRAB on real units |
| `schema_check.py` | check each file against its schema; no arguments |
| `check.sh` | all checks and `cargo test` |

## Ports

`15000 + family index * 100 + model index` (`_komand/generate_device_apis.py:115`). The range in use is 15000 to 16303. The ports are addresses in the specification.

## Service routes and topics

Each model `api.json` names: HTTP `/api/instrument/<Family>/<Model>`, WebSocket `/ws/instrument/<Family>/<Model>`, a Unix socket under `/run/apk/instruments/`, and these topics.

- `APK.audio/Gui/Komands/<Family>/<Command>`: a command in.
- `APK.audio/System/Protocols/visa/Device/<Family>/<Model>/<Dev>/Reading/<command>`: a reading out, retained (`_komand/generate_device_apis.py:524`).
- `APK.audio/System/Gui/Panels/<device>`: a stamped panel, retained.

## Generated API rules

- A model is a folder that holds `<Model>.gui`. Spaces in a model name become `_` in the service path.
- Command source, in order: the model's own `.komand` table, the donor in `baselines/donors.json`, the baseline `<Family>_Baseline`. The source is `inherited_from`.
- `retired` commands are not published. `model_only` keeps a command off other models (`_komand/generate_device_apis.py:606`).
- `payload_format` for each verb: `set` takes `command`, `value`, `input_name`; `rig` takes `command` and its arguments; `nab` and `do` take `command`.
- `IDN_ALIASES` gives other `*IDN?` names to a model (`HP_8903B` answers as `8903B`), as `aliases` (`:251`).
- GRAB: stacked queries of at most 240 bytes each (`:346`), `*IDN?` and `*OPT?` last (`:353`); endpoint fields `commands`, `queries`, `chunks`, `max_command_bytes`, `qualified` (`:386`).
- UTOPIA: the `nab`s marked `"utopia": "reading"` in the model's own table, stacked with the ladder 10, 5, 3, 2, 1, 0; fields `readings`, `asks`, `left_out`, `ladder`, `max_command_bytes` (`:450`).

## Bench evidence

- `compile_grab.py` reads `models{<model>: {family, units, qualified[{command, units, first}], refused[{command, why}]}}`.
- `qualify_grab.py` (needs `paho-mqtt`; default broker `127.0.0.1:1883`) publishes each part to `<unit base>/Write` with QoS 1, waits up to 60 s for `…/Reply` (`command`, `raw`, `error`), and writes `grab_qualified[{unit, when, ok, parts[{part, expected, answered, ok, error}]}]` into the `qualified.json`.

## Generated family pages

`family_sdk_docs.py` writes each family's `README.md` and `Documentation/…/SDK/` pages from `thing.json` (`roles`, `about`, `io` or `inputs`, `repository`, `no_box`) and the BIM library. It replaces the text between `<!-- sdk:io -->` and `<!-- /sdk:io -->` (`_komand/family_sdk_docs.py:172`) and keeps the `wiki:smoke` block.

## `ports.json` and related

`ports.json`: `port_base`, `ports_per_family`, `family_lanes`, `instruments{"<Family>/<Model>": {port, path, socket}}`. `retired_ports.json`: `retired{"<Family>/<Model>": {port, retired, why}}`.

## Who else reads these files

- WEB.OsApi reads `families.json` (`WEB.OsApi/SRC/os_roots.py:146`) and serves `/api/instrument/api`, `/status`, `/gui`, `/panel`, `/send` (`WEB.OsApi/SRC/server.py:25`).
- The NMOS bridge reads `INSTRUMENT.Router/gui/Cards.json` (`PROTOCOL.discovery.NMOS/SRC/bridge/src/routermain.rs:52`).
- PLUGIN.VISA reads the `declared` block of a `<Model>.gui` (`PLUGIN.VISA/SRC/src/bin/apk-visa/visa/declared_registry.rs:34`).
- The panel files in each family are stamped by ORCHESTRATOR.hunter.VISA; each family page lists their keys.

## Known gaps

- On 2026-12-24 `generate_panels.py --check` (DATABASE.server.BIM) reports `manifest.json` and some family tables and panels as different from BIM. The family pages name their files.
- The header of `generate_device_apis.py` gives the port range as 15000 to 16299; the allocation reaches 16303.

## Readers of this library

- NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the folder into their images.
- AUDIO.komand reads `.komand` tables from `KOMAND_REPO_PATH`.
- DATABASE.server.BIM generates panels and command tables into the family folders.

## External standards

- SCPI-99 header paths and short forms.
- IEEE 488.2 common commands and response separators.
- VISA resource strings.
- JSON Schema draft 2020-12 (a subset).

## Audit coverage

Read (2026-12-24): all Python files in `_komand/` (including the three tests), `known_devices.rs`, all schemas, `check.sh`, `Cargo.toml`, both `.gitignore` files, `declared.json`, `monitor.json`, `retired_ports.json`, `families.json`, `baselines/donors.json`, `README.md`.

Sampled only (bulk data): `manifest.json`, `knownDevices.json`, `ports.json`, `baselines/Counter.json`, `CommandList.csv`, `_datasets/Instrument functions.csv`, `spectrum_presets.json`, `komands.cad.json`, `komands.dxf`, `.gitmodules`.

Not read: `CommandList.xlsx`, `_datasets/Instrument functions.xlsx`, the `DAQ`, `SMU` and `VNA` baselines. Family files are covered on the family pages. No test or check was run except `generate_panels.py --check`.
