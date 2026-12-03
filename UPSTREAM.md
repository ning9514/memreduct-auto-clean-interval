# Upstream provenance and modifications

## Original project

- Project: Mem Reduct
- Upstream repository: https://github.com/henrypp/memreduct
- Upstream author and copyright holder: Henry++
- Stable source used for the local build: `2f5c55d15f69a2c88859e036b16c6f4c971e1968` (`v.3.5.2`, 2025-04-01)

## Derivative

- Maintainer: https://github.com/ning9514
- Repository: https://github.com/ning9514/memreduct-auto-clean-interval
- Build branch: `stable-3.5.2`
- Modification date: 2026-12-04
- Status: unofficial derivative; not affiliated with or endorsed by the upstream author

## Changes

1. Added a minimum interval for threshold-triggered automatic cleanup.
2. Added the persisted `AutoreductCooldownValue` setting, defaulting to 30 seconds and clamped to 5–3600 seconds.
3. Added Memory settings UI and English, Simplified Chinese, and Traditional Chinese text.
4. Added compatibility with the public `routine` API and the local Visual Studio 2022 build environment.

The separate periodic auto-clean setting (`AutoreductIntervalEnable` / `AutoreductIntervalValue`) is unchanged.

## Licensing

The original project and this derivative are distributed under the GNU General Public License version 3. The complete license text is in [LICENSE](LICENSE). Upstream copyright notices and source-file headers are preserved.

The build dependencies [henrypp/routine](https://github.com/henrypp/routine) and [henrypp/builder](https://github.com/henrypp/builder) are GPLv3-licensed and are not vendored in this repository.
