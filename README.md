> **非官方衍生项目（Unofficial derivative）**：本项目由 [ning9514](https://github.com/ning9514) 维护，基于 Henry++ 的原始项目 [henrypp/memreduct](https://github.com/henrypp/memreduct)，与上游作者无隶属或背书关系。原始版权归 Henry++ 所有，本项目继续按 GPLv3 发布。来源和修改记录见 [UPSTREAM.md](UPSTREAM.md)。


<h1 align="center">Mem Reduct</h1>

<p align="center">
	<a href="https://github.com/henrypp/memreduct/releases"><img src="https://img.shields.io/github/v/release/henrypp/memreduct?style=flat-square&include_prereleases&label=version" /></a>
	<a href="https://github.com/henrypp/memreduct/releases"><img src="https://img.shields.io/github/downloads/henrypp/memreduct/total.svg?style=flat-square" /></a>
	<a href="https://github.com/henrypp/memreduct/issues"><img src="https://img.shields.io/github/issues-raw/henrypp/memreduct.svg?style=flat-square&label=issues" /></a>
	<a href="https://github.com/henrypp/memreduct/graphs/contributors"><img src="https://img.shields.io/github/contributors/henrypp/memreduct?style=flat-square" /></a>
	<a href="https://github.com/henrypp/memreduct/blob/master/LICENSE"><img src="https://img.shields.io/github/license/henrypp/memreduct?style=flat-square" /></a>
</p>

-------

<p align="center">
	<img src="/images/memreduct.png?cachefix" />
</p>

### 项目简介

本项目基于 Mem Reduct `v3.5.2` 稳定版，修复“内存持续高于阈值且无法有效压缩时，程序反复触发自动清理并造成系统卡顿”的问题。

- 为阈值触发的自动清理增加可配置最短间隔，默认 30 秒，可调范围 5–3600 秒
- 保留原有的按时间定期清理功能
- 包含英文、简体中文和繁体中文界面文本
- 保留上游版权、GPLv3 许可证和原始项目声明

### Description:
Lightweight real-time memory management application to monitor
and clean system memory on your computer.

The program used undocumented internal system features (Native API) to clear
system cache (system working set, working set, standby page lists, modified page
lists) with variable result ~10-50%. Application it is compatible with Windows XP SP3 and
higher operating systems, but some general features available only since Windows Vista.

You can download either the installer or portable version. For correct working you are require administrator rights.

```
To activate portable mode, create "memreduct.ini" in application folder, or move it from "%APPDATA%\Henry++\Mem Reduct".
```

### System requirements:
- Windows 7, 8, 8.1, 10, 11 32-bit/64-bit/ARM64
- An SSE2-capable CPU
- <s>KB2533623</s> KB3063858 update for Windows 7 was required [[x64](https://www.microsoft.com/en-us/download/details.aspx?id=47442) / [x32](https://www.microsoft.com/en-us/download/details.aspx?id=47409)]

### Minimum automatic cleanup interval:
The threshold-triggered automatic cleanup has a configurable minimum interval in **Settings > Memory cleanup > Min. threshold cleanup interval**.
- Default: 30 seconds
- Allowed range: 5–3600 seconds
- The separate periodic "Clean every" option is unchanged.

### Donate:
- [Bitcoin](https://www.blockchain.com/btc/address/1LrRTXPsvHcQWCNZotA9RcwjsGcRghG96c) (BTC)
- [Ethereum](https://www.blockchain.com/explorer/addresses/eth/0xe2C84A62eb2a4EF154b19bec0c1c106734B95960) (ETC)
- [Paypal](https://paypal.me/henrypp) (USD)
- [Yandex Money](https://yoomoney.ru/to/4100115776040583) (RUB)

### GPG Signature:
Binaries have GPG signature `memreduct.exe.sig` in application folder.

- Public key: [pubkey.asc](https://raw.githubusercontent.com/henrypp/builder/master/pubkey.asc) ([pgpkeys.eu](https://pgpkeys.eu/pks/lookup?op=index&fingerprint=on&search=0x5635B5FD))
- Key ID: 0x5635B5FD
- Fingerprint: D985 2361 1524 AB29 BE73 30AC 2881 20A7 5635 B5FD
---
- Website: [github.com/henrypp](https://github.com/henrypp)
- Support: sforce5@mail.ru
---
(c) 2011-2025 Henry++
