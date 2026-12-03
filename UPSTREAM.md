# Upstream provenance and modifications

## Original project

- Project: Mem Reduct
- Upstream repository: https://github.com/henrypp/memreduct
- Upstream author and copyright holder: Henry++ (`(c) 2011-2026 Henry++`)
- Upstream source commit used for this derivative: `42ca05021c9095d77886857c830480a035883082` (2026-11-22)
- Upstream version tree: 3.5.3 development source

## Derivative

- Maintainer: https://github.com/ning9514
- Repository: https://github.com/ning9514/memreduct-auto-clean-interval
- Modification date: 2026-12-03
- Status: unofficial derivative; not affiliated with or endorsed by the upstream author

## Changes

1. Replaced the fixed 30-second cooldown for threshold-triggered automatic cleanup with the persisted `AutoreductCooldownValue` setting.
2. Added a settings control for the minimum threshold-cleanup interval, clamped to 5–3600 seconds and defaulting to 30 seconds.
3. Added English, Simplified Chinese, and Traditional Chinese resource text. Other locales fall back to the English resource string until translated.

The periodic auto-clean setting (`AutoreductIntervalEnable` / `AutoreductIntervalValue`) is unchanged.

## Licensing

The original project and this derivative are distributed under the GNU General Public License version 3. The complete license text is in [LICENSE](LICENSE). Upstream copyright notices and source-file headers are preserved.

The build dependency [henrypp/routine](https://github.com/henrypp/routine) is also GPLv3-licensed and is not vendored in this repository.

## Build dependency note

Upstream's Visual Studio project expects the `routine` source tree at `..
outine\src`. The public `routine` master checked during this derivative's preparation exposes the `_ex` configuration helpers while the upstream Mem Reduct development tree calls the short helper names with a section argument. Consequently, a clean build against the current public `routine` master fails in the untouched upstream source as well. This limitation is documented rather than hidden; runtime validation of this derivative should use the matching dependency revision from the upstream author's build environment when available.
