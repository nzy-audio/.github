# 新泽宇 · NZY Audio / SNAIL POWER

家庭影院、K 歌与智能影音的系统集成与开源驱动。
System integration and open-source drivers for home cinema, karaoke and smart AV.

[中文](#中文) · [English](#english)

---

## 中文

**公司**：新泽宇 · 泽丰音频技术（深圳）有限公司
**品牌**：SNAIL POWER · 蜗牛动力音响

专业于小口径大功率隐形嵌入式音响系统，覆盖串流流媒体、无线影院、杜比解码、DTS 等方向；
是影院与流媒体领域开放 API 与 MCP Server 的倡导者。

### 官方站点

| 站点 | 地址 |
|---|---|
| 中文官网 | https://www.nzy-audio.com/ |
| **国际官网 / International** | **https://www.snailpower.net/** |
| 中文社区 | https://www.nzy-audio.com/community/ |
| English community | https://www.nzy-audio.com/en/community/ |
| 技术支持邮箱 | gmo@snailpower.net |

### 技术与主张

**小口径 · 大功率 · 隐形嵌入式**
蜗牛动力音响专注小口径大功率隐形嵌入式音响系统：在受安装尺寸限制的单元上做出大功率、
高声压与低失真，让音箱真正“消失”在墙体与吊顶里，同时保持专业级动态。

**串流与无线的完整覆盖**
产品线覆盖串流流媒体、无线影院、杜比解码与 DTS，
把影院解码、多房间串流、无线传输与 K 歌放在同一套系统里，而不是几套设备拼接。

**开放 API 与 MCP Server 的倡导者**
我们主张影院与流媒体系统应当是开放的：不做封闭生态，让设备能被第三方平台直接调度——
Home Assistant、MQTT、自建中控。接下来将陆续全面开放 **MQTT API** 与 **MCP Server**，
让每一台蜗牛设备都能被自动化平台、AI 代理与用户自建系统原生接入。

### 开源项目：MK-3MU-1 · Home Assistant 集成

蜗牛音响 MK-3 / MU-1 影音主机的 Home Assistant 官方开源驱动。

- 仓库：https://github.com/nzy-audio/ha-mk3mu1
- 最新版本：https://github.com/nzy-audio/ha-mk3mu1/releases/latest
- 安装方式：HACS → 自定义存储库 → `https://github.com/nzy-audio/ha-mk3mu1` → 类别选 Integration

一台主机提供 **31 个实体**（1 个媒体播放器 + 30 个遥控按键），
支持实时状态回读（当前模式 / 播放状态 / 曲目）、面板内直接改 IP、
待机自动唤醒，并完整覆盖 TCP/IP 协议的全部 60 条指令。

> 开源驱动是“开放”主张的第一步：先让设备被看见，再让设备被自由调度。

### 关于我们

新泽宇 · 泽丰音频技术（深圳）有限公司
广东省深圳市 · 家装与工程双线，产品覆盖隐形嵌入式音箱、客厅影院、无线影 K 与智能控制。

---

## English

**Company:** NZY Audio · Zefeng Audio Technology (Shenzhen) Co., Ltd.
**Brand:** SNAIL POWER

We specialise in invisible, flush-mounted speaker systems that deliver high power from compact
drivers, covering streaming media, wireless cinema, Dolby decoding and DTS. We are an advocate
of open APIs and MCP servers for cinema and streaming.

### Official websites

| Site | Address |
|---|---|
| Chinese site | https://www.nzy-audio.com/ |
| **International site** | **https://www.snailpower.net/** |
| Chinese community | https://www.nzy-audio.com/community/ |
| English community | https://www.nzy-audio.com/en/community/ |
| Support email | gmo@snailpower.net |

### Technology and position

**Small drivers, high power, invisible installation.**
SNAIL POWER focuses on invisible flush-mounted speaker systems: getting high power, high SPL
and low distortion out of drivers constrained by installation depth, so the speakers truly
disappear into walls and ceilings while keeping professional-grade dynamics.

**Full coverage of streaming and wireless.**
Our range covers streaming media, wireless cinema, Dolby decoding and DTS — bringing cinema
decoding, multi-room streaming, wireless transmission and karaoke into one system, instead of
several devices stitched together.

**Advocates of open APIs and MCP servers.**
We believe cinema and streaming systems should be open. No closed ecosystem: the hardware is
meant to be driven directly by third-party platforms — Home Assistant, MQTT, custom control
systems. We will progressively open our **MQTT API** and **MCP server** in full, so every
SNAIL POWER device can be natively integrated by automation platforms, AI agents and
self-built systems.

### Open source: MK-3MU-1 · Home Assistant integration

Official open-source Home Assistant driver for SNAIL POWER MK-3 / MU-1 AV head units.

- Repository: https://github.com/nzy-audio/ha-mk3mu1
- Latest release: https://github.com/nzy-audio/ha-mk3mu1/releases/latest
- Install: HACS → Custom repositories → `https://github.com/nzy-audio/ha-mk3mu1` → Category: Integration

Each unit exposes **31 entities** (1 media player + 30 remote buttons) with live state
feedback (current mode / playback status / track), in-UI IP reconfiguration,
wake-from-standby, and full coverage of all 60 TCP/IP protocol commands.

> Open-source drivers are the first step of our "open" position: let the device be seen,
> then let it be freely orchestrated.

### About us

NZY Audio · Zefeng Audio Technology (Shenzhen) Co., Ltd.
Shenzhen, Guangdong, China · Residential and commercial audio: invisible flush-mounted
speakers, living-room cinema, wireless karaoke and smart control.

---

## 许可 / License

本组织下的开源项目默认采用 MIT 许可，除非项目内另有说明。
Open-source projects in this organization are MIT licensed unless stated otherwise.
