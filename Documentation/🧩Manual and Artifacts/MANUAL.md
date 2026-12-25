# Manual: the instrument library

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This library tells APK.audio what each bench instrument is. It holds panels, model records and command tables for 185 models in 14 families.

## Before you start

- You need Python 3 for the generators and checks.
- You need the APK.audio stacks to use the panels.
- The command table tools need the `AUDIO.komand` crate and Rust.

## Install and start

The library is data. You do not start it.

1. Clone the repository with `--recurse-submodules`.
2. Keep the folder at `PODS/POD.THICK/INSTRUMENTS` in the APK.audio tree.
3. Build the images that copy it, when you want the change to run.

## Operate

### Change a model

1. Edit the BIM part of the model in DATABASE.server.BIM.
2. Run the BIM panel generator.
3. Run `python3 _komand/generate_device_apis.py`.
4. Run `python3 _komand/family_sdk_docs.py <Family>`.
5. Commit the family repository.
6. Commit the new family pointer here.

### Check the library

1. Run `_komand/check.sh`.
2. Read each line that reports a stale or unknown file.
3. Correct the source, then run the check again.

> **CAUTION:** `qualify_grab.py` sends queries to real instruments. Run it only when the bench is free.

### Declare a silent instrument

1. Open the Discovery page.
2. Use Declare for the address.
3. Commit the change to `_komand/declared.json`.

## Screen description

The first picture is the real output of the library checks on the date of this page.

![Output of the library check commands](../%F0%9F%93%B8Shots/library-checks.png)

*Output of the library check commands*

The next pictures are panel templates with no unit connected.

![The 34401A multimeter panel template](../%F0%9F%93%B8Shots/panel-34401A.png)

*The 34401A multimeter panel template*

![The 6060B electronic load panel template](../%F0%9F%93%B8Shots/panel-6060B.png)

*The 6060B electronic load panel template*

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The check reports a stale spec | A table changed and `api.json` did not | Run `generate_device_apis.py` |
| The panel generator reports stale files | A generated file was edited by hand | Move the edit into the BIM part before you regenerate |
| A family tab is empty | The image was built without the submodule | Update the submodules, then build again |
| The VISA plugin does not build | `_komand/knownDevices.json` is missing | Restore the file from git |
| Ports moved after you added a model | Ports come from the model order | Review the `ports.json` diff |

## Limits

- Only 18 models have a `.komand` table.
- The families Counter, DAQ, SMU and VNA have no table.
- Nine generated files differ from the BIM library on the date of this page.
- A command marked `unverified` was never answered by an instrument.

## Families

| Family | Is | Models | Tables |
|---|---|---:|---:|
| [Counter](../../INSTRUMENT.Counter/Documentation/README.md) | Frequency, period and interval counters. | 6 | 0 |
| [DAQ](../../INSTRUMENT.DAQ/Documentation/README.md) | Data acquisition and switch units: many inputs scanned into readings. | 4 | 0 |
| [DMM](../../INSTRUMENT.DMM/Documentation/README.md) | Digital multimeters. | 15 | 1 |
| [Distortion](../../INSTRUMENT.Distortion/Documentation/README.md) | Audio analysers: a generator, distortion and level meters, and a scope view. | 2 | 1 |
| [Generator](../../INSTRUMENT.Generator/Documentation/README.md) | Function and arbitrary waveform generators. | 24 | 2 |
| [LCR](../../INSTRUMENT.LCR/Documentation/README.md) | LCR meters: component impedance. | 1 | 1 |
| [Load](../../INSTRUMENT.Load/Documentation/README.md) | Electronic DC loads: they sink a supply and meter it. | 4 | 1 |
| [Oscilloscope](../../INSTRUMENT.Oscilloscope/Documentation/README.md) | Oscilloscopes: waveforms on screen and measurements on them. | 33 | 2 |
| [Power](../../INSTRUMENT.Power/Documentation/README.md) | DC power supplies: they source, and meter what they source. | 36 | 4 |
| [Router](../../INSTRUMENT.Router/Documentation/README.md) | Switch and routing mainframes: inputs routed to outputs. | 2 | 1 |
| [SMU](../../INSTRUMENT.SMU/Documentation/README.md) | Source-measure units: source and measure on the same terminals. | 18 | 0 |
| [Spectrum](../../INSTRUMENT.Spectrum/Documentation/README.md) | Spectrum analysers: a trace on screen and markers on it. | 28 | 3 |
| [TestSet](../../INSTRUMENT.TestSet/Documentation/README.md) | Radio communication test sets. | 4 | 2 |
| [VNA](../../INSTRUMENT.VNA/Documentation/README.md) | Vector network analysers: stimulus, response and the trace. | 8 | 0 |
