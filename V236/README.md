# MemGo V236 · USB 固件升级

2026-12-31　·　开发测试版　·　BK7259 / 16 MB PSRAM / eMMC / 四色屏

[下载完整升级包（ZIP）](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236/MemGo-V236-OTA.zip)　·　[仅下载签名固件（PKG）](https://github.com/halleytoken/MemgoRelease/raw/refs/heads/main/V236/memgo-dev-236.pkg)　·　[校验清单](https://github.com/halleytoken/MemgoRelease/blob/main/V236/SHA256SUMS)　·　[更新说明](https://github.com/halleytoken/MemgoRelease/blob/main/V236/更新说明.md)

> **仅供有人值守的开发台架使用。** 沿用受监护充电和关机充电配置。接入 USB 前请核实电芯、极性和温度条件。外部电源模拟电池时，须先确认已妥善处理充电回流。

## V236 更新内容

整库下发时，可在 Windows 版 MemGo PC Demo 0.3.31 的「数据与文件 → 发送文件」中填写「本次变动数」。例如库中有 924 条记忆，本次更新 4 条，填 4 即可让工牌显示 `4 memories`。

| 本次变动数 | 整库提交成功后的工牌显示 |
| --- | --- |
| 正整数 | 显示指定的变动条数 |
| 0 | 显示 0，重启后仍保留 |
| 留空 | 设备自动比较新旧库。没有变化或无法比较时，保留原数字，不触发记忆刷新 |

「PC 申报总数」通常留空。使用自定义 JSON 时，自动比较需要省略 `data.meta.updated_memory_count`。断点续传须沿用原文件、任务 ID 和元数据。修改变动数后请新建任务。

本版使用 SDK 0.8.13，沿用 V235 的固定资料布局和电量位置。需要设备查询或自动比对时，请先在 PC 上把活动 WAL 库导出为独立的 SQLite 快照（DELETE 日志模式）。下发整库前先备份，工牌待办须单独拉取。

## USB 升级步骤

适用于支持同一开发签名和 USB 升级的 MemGo BK7259 测试设备。升级同时更新 CP 和 AP，保留 PIN、录音和业务数据，未启用首次启动清空。

1. 备份重要录音、记忆库和待办，停止录音并等待保存和同步完成。将目标工牌放稳在已接好数据线的 USB 底座上，关闭其他占用工牌的程序。
2. 解压 ZIP，核对 memgo-dev-236.pkg 的文件大小和 SHA-256。若已单独下载 PKG，可直接校验。校验不符时请停止安装并重新下载。
3. 打开 Windows 版 MemGo PC Demo 0.3.31（SDK 0.8.13），在「接入与授权」中连接目标工牌，核对设备编号并使用本机用户 PIN 登录。
4. 进入「固件升级」，选择 memgo-dev-236.pkg，填写重连所需的用户 PIN。点击「BK 固件升级（PKG）」，等待设备检查、上传和验签完成。
5. 在确认窗口核对设备编号、目标版本 236 和下方的包 ID，确认安装并重启。保持供电和 USB 连接，等待自动重连。
6. 在「BK 升级状态」中确认运行版本和目标版本都是 236，状态为 confirmed，健康检查通过，包 ID 与下方一致。核对录音、记忆库和待办。

若安装应答丢失或自动重连超时，请保持供电，等设备重启和存储初始化完成。重新登录原设备后先查询「BK 升级状态」。若状态仍未知或健康检查失败，请保留日志，避免重复安装或恢复出厂。

## 固件校验

| 项目 | 预期值 |
| --- | --- |
| 目标版本 | `236` |
| 签名固件 | `memgo-dev-236.pkg` |
| 文件大小 | 1,403,216 字节 |
| SHA-256 | `e253e9e34f51e878fe7975fca379eaa2396d2a01dcce543414171c5850fe41b4` |
| 包 ID | `fw-e253e9e34f51e878fe7975fca379eaa2.pkg` |

在解压目录用 PowerShell 核对 PKG。ZIP 的 SHA-256 见页首校验清单。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\memgo-dev-236.pkg"
```

## 验证范围

已完成 16 MB 双镜像构建、签名及 CRC 校验、模拟 OTA 确认和损坏包拒绝测试。主机使用约 308 MB 的快照验证了指定 4、指定 0、自动比对、断点续传和回读。V234、V235 固件中的公钥均可验证本包签名。

本版尚未完成实板升级验收。升级后请核对原有数据，复测变动数显示、实际刷屏次数和 USB 续传。
