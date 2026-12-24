# EI Analytic API reference

Source: `ApiWeb.pdf`, last updated June 20, 2024. All endpoints in this table use POST JSON under `https://api.eianalytic.com/ApiWeb.svc/`. Other known EI Analytic surfaces are tracked separately in [services.md](services.md); the secondary `getCustomDataCompress` contract is not assumed or exposed as a supported command.

## Status envelope

Responses normally have the shape `[{"Key": {"StatusNumber": 0, "Description": "OK"}, "Value": ...}]`. The CLI exposes it as `{status: {number, description, configs}, data}`. Tabular responses containing `columns` and `data` are expanded to objects.

## Hierarchy and measurements

| CLI command | Endpoint | Options | Output |
| --- | --- | --- | --- |
| `companies` | `GetCompanies` | none | JSON |
| `areas` | `GetAreas` | `--company` | JSON |
| `machines` | `GetMachines` | `--area` | JSON |
| `points` | `GetPoints` | `--machine` | JSON |
| `axes` | `GetAxis` | `--machine`, `--point` | JSON |
| `history` | `GetAllHistoryMeasures` | `--machine`, `--point`, `--axis`, `--start`, `--end`; optional `--rms` | JSON |
| `sensor-data` | `GetDataBySensor` | `--phantom`, `--start`, `--end` | JSON |
| `units` | `GetUnits` | none | JSON |
| `extra-values` | `GetExtraValues` | `--machine`, `--point`, `--unit`, `--start`, `--end` | JSON |
| `current` | `GetCurrentMeasures` | optional `--company`, `--area`, `--machine`, `--point`, `--axis` (defaults `-1`) | JSON |
| `all-current` | `GetAllCurrentMeasures` | optional `--since` | JSON |

## Devices and binary data

| CLI command | Endpoint | Options | Output |
| --- | --- | --- | --- |
| `devices` | `GetDevices` | optional hierarchy filters, defaults `-1` | JSON |
| `devices-by-code` | `GetDevicesByCode` | `--codes` comma-separated | JSON |
| `all-devices` | `GetAllDevices` | none | JSON |
| `assignments` | `GetPhantomAssignedMachines` | optional `--code` | JSON |
| `fft` | `GetFFT_Base64` | `--machine`, `--point`, `--file`; optional boolean axis/output/signal/frequency | JSON; signal decoded into a `values` number array |
| `thermo` | `GetThermoData` | `--machine`, `--point`, `--file`, `--output-file` | image file at `--output-file`; JSON with its path and size |

FFT output types: `1` FFT, `2` TWF. Signal types: `0` G, `1` mm/s2, `2` mm/s, `3` in/s, `4` micrometers, `5` mils, `6` GE. The boolean `axis` option controls inclusion of the signal axis and defaults to true. The service's `hz` field is counterintuitive: `false` means Hz and `true` means CPM.

## Authentication and compatibility

Every command except `help` needs `EIA_TOKEN`, or `EIA_EMAIL` and `EIA_PASSWORD` (plus `EIA_DATABASE` when the account has several databases). `login` always uses the email and password, calls the `Login` endpoint, and prints a redacted JSON result.

| Deprecated endpoint | Replacement | CLI command |
| --- | --- | --- |
| `GetHistoryMeasures` | `GetAllHistoryMeasures` | `history` |
| `GetFFT` | `GetFFT_Base64` | `fft` |

`raw` is experimental. It reaches endpoints outside these tables, needs `EIA_ALLOW_RAW=1`, and has no compatibility guarantee.

Verification status:

- Upstream documentation version: June 20, 2024.
- Commands and endpoints checked against the CLI source: December 24, 2026. An offline test fails if a table row and the CLI disagree.
- Live API: not verified in this review.

## Reason codes

| Code | Reason |
| ---: | --- |
| 1 | Requested |
| 2 | Scheduled |
| 3 | Alarm |
| 4 | Route |
| 5 | ManualData |
| 6 | SoftReset |
| 7 | internalRMS |
| 8 | SensorAlarm |
| 9 | OffRoute |
| 10 | SmallThermalImage |

All real values returned by `GetAllCurrentMeasures` are metric. Session tokens expire after 24 hours without activity.
