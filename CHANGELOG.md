# Changelog

This project follows [Semantic Versioning](https://semver.org/). See [CONTRIBUTING.md](CONTRIBUTING.md#versions-and-releases) for the policy.

## Unreleased (planned as 0.1.0)

First version of this independent integration. It is not affiliated with or endorsed by EI Analytic.

### Included

- Agent Skill `ei-analytic` and a zero-dependency CLI for Node.js 18 or newer.
- Hierarchy: `companies`, `areas`, `machines`, `points`, `axes`.
- Measurements: `current`, `all-current`, `history`, `sensor-data`, `extra-values`, `units`.
- Devices: `devices`, `devices-by-code`, `all-devices`, `assignments`.
- Signals and images: `fft` (FFT and TWF) and `thermo`.
- `login`, and `raw` as an experimental, opt-in command.

### Known limitations

- Based on upstream documentation dated June 20, 2024. The tests are offline and do not call the live API.
- `getCustomDataCompress` is not supported because its contract is not documented here.
