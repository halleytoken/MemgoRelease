# MemGo 固件下载

**[下载 V238 USB 升级包（ZIP）](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V238/MemGo-V238-OTA.zip)**　·　[查看更新说明](V238/更新说明.md)　·　[查看升级步骤](V238/README.md#usb-升级步骤)

> V238 仅供有人值守的开发台架使用。已合入 V236.1 的电源键补丁，保留 V237 的 V27 记忆库增量写入。设备显示 `23601` 时可直升 V238，请先查看[版本提示](V238/README.md#升级前确认版本)。

适用于 MemGo BK7259 测试设备。请先备份重要录音、记忆库和待办。解压 ZIP 后，在 Windows 版 MemGo PC Demo 0.3.31 的「固件升级」中选择「BK 固件升级（PKG）」，加载对应版本的签名固件。

## 版本记录

每个版本目录中的 `README.md` 说明功能变化、升级步骤和已知限制。

| 版本 | 发布日期 | 主要变化 | 下载与校验 |
| --- | --- | --- | --- |
| [V238](V238/README.md) · 开发测试版 | 2027-01-01 | [电源键统一开关机，保留 V27 增量写入](V238/更新说明.md) · 自动深睡长按可关机，关机后录音键无响应 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V238/MemGo-V238-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V238/memgo-dev-238.pkg) · [SHA-256](V238/SHA256SUMS) |
| [V237](V237/README.md) · 开发测试版 | 2026-12-31 | [V27 记忆库增量增删改](V237/更新说明.md) · 同一笔事务按记忆 ID 去重，保留 V236 整库计数规则 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V237/MemGo-V237-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V237/memgo-dev-237.pkg) · [SHA-256](V237/SHA256SUMS) |
| [V236.1](V236.1/README.md) · V236 补丁 | 2027-01-01 | [电源键统一开关机](V236.1/更新说明.md) · 自动深睡长按可关机，关机后录音键无响应，升级编号 `23601` | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236.1/MemGo-V236.1-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236.1/memgo-dev-23601.pkg) · [SHA-256](V236.1/SHA256SUMS) |
| [V236](V236/README.md) · 开发测试版 | 2026-12-31 | [整库下发时指定记忆变动数](V236/更新说明.md) · 支持填 0 或留空自动比对，更新至 SDK 0.8.13 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236/MemGo-V236-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236/memgo-dev-236.pkg) · [SHA-256](V236/SHA256SUMS) |
| [V234](V234/README.md) · 开发测试版 | 2026-12-30 | [个人资料间距和电量对齐](V234/更新说明.md) · 记忆变动数、独立待办、录音红色呼吸灯 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V234/MemGo-V234-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V234/memgo-dev-234.pkg) · [SHA-256](V234/SHA256SUMS) |
| [V217](V217/README.md) · 开发测试版 | 2026-12-29 | [自动深睡后短按电源键闪白灯](V217/更新说明.md) · 长按开机提前亮白灯，松手且刷屏完成后空闲 15 秒再休眠 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V217/MemGo-V217-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V217/memgo-dev-217.pkg) · [SHA-256](V217/SHA256SUMS) |
| [V215](V215/README.md) · 开发测试版 | 2026-12-29 | [录音红灯每 2 秒短闪一次](V215/更新说明.md) · 空闲 15 秒深睡、开机短振、接电白灯、新头像和单文件记忆库 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V215/MemGo-V215-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V215/memgo-dev-215.pkg) · [SHA-256](V215/SHA256SUMS) |
| [V212](V212/README.md) · 开发测试版 | 2026-12-29 | [恢复三种深睡唤醒方式](V212/更新说明.md) · 电源键开机、录音键直录、插入 USB 自动开机 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V212/MemGo-V212-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V212/memgo-dev-212.pkg) · [SHA-256](V212/SHA256SUMS) |
| [V211](V211/README.md) · 开发测试版 | 2026-12-28 | 更新工牌背景、待办圆角和资料标题，放大邮箱文字，恢复录音振动及红灯提示 | [ZIP](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V211/MemGo-V211-OTA.zip) · [PKG](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V211/memgo-dev-211.pkg) · [SHA-256](V211/SHA256SUMS) |
| [V200](V200/README.md) · 首次预发布 | 2026-12-28 | 工牌头像修复、USB 传输优化、双键唤醒、低功耗录音、分电脑授权 | [发布页](https://github.com/halleytoken/MemgoRelease/releases/tag/V200) · [ZIP](V200/MemGo-V200-OTA.zip) · [SHA-256](V200/SHA256SUMS) |
