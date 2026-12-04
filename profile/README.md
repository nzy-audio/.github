# 新泽宇 · NZY Audio / SNAIL POWER

家庭影院、K 歌与智能影音的系统集成与开源驱动。
System integration and open-source drivers for home cinema, karaoke and smart AV.

[中文](#中文) · [English](#english)

---

## 中文

泽丰音频技术（深圳）有限公司，品牌 **新泽宇 / SNAIL POWER（蜗牛动力音响）**，
专注家庭影院、客厅影院与 K 歌系统：整机、音箱、无线音频与智能控制。

### 官方站点

| 站点 | 地址 |
|---|---|
| 中文官网 | https://www.nzy-audio.com/ |
| **国际官网 / International** | **https://www.snailpower.net/** |
| 中文社区 | https://www.nzy-audio.com/community/ |
| English community | https://www.nzy-audio.com/en/community/ |
| 技术支持邮箱 | gmo@snailpower.net |

### 技术与主张

**小口径 · 大功率**
蜗牛动力音响在“小口径单元实现大功率、高声压、低失真”这一方向上拥有长期积累与卓越成就，
让隐形音箱、超薄回音壁这类受限于安装尺寸的产品，在真实住宅空间里也能呈现专业级动态。

**串流音乐开放的倡导者**
我们主张 Wi-Fi 串流音响应当是开放的：不做封闭生态，让音箱能被第三方系统直接调度——
Home Assistant、MQTT、自建中控，而不是只能被单一 App 掌控。

**持续全面开放**
接下来将陆续全面开放 **MQTT API** 与 **MCP Server**，
让每一台蜗牛设备都能被自动化平台、AI 代理与用户自建系统原生接入。

**解码与无线的全面融合**
杜比解码、DTS、5.8G 无线与串流音乐正在走向统一：
一套硬件同时满足影院解码、低延迟游戏、多房间串流与 K 歌，而不是几套系统拼在一起。

### 开源项目：MK-3MU-1 · Home Assistant 集成

蜗牛音响 MK-3 / MU-1 影音主机的 Home Assistant 官方开源驱动。

- 仓库：https://github.com/nzy-audio/ha-mk3mu1
- 最新版本：https://github.com/nzy-audio/ha-mk3mu1/releases/latest
- 安装方式：HACS → 自定义存储库 → `https://github.com/nzy-audio/ha-mk3mu1` → 类别选 Integration

一台主机提供 **31 个实体**（1 个媒体播放器 + 30 个遥控按键），
支持实时状态回读（当前模式 / 播放状态 / 曲目）、面板内直接改 IP、
待机自动唤醒，并完整覆盖 TCP/IP 协议的全部 60 条指令。

> 开源驱动是我们“开放”主张的第一步：先让设备被看见，再让设备被自由调度。

### 关于我们

泽丰音频技术（深圳）有限公司
广东省深圳市 · 家装与工程双线，产品覆盖隐形音箱、客厅影院、无线影 K 与智能控制。

---

## English

Zefeng Audio Technology (Shenzhen) Co., Ltd. — brands **NZY Audio / SNAIL POWER** —
designs and manufactures home cinema, living-room cinema and karaoke systems:
hardware, speakers, wireless audio and smart control.

### Official websites

| Site | Address |
|---|---|
| Chinese site | https://www.nzy-audio.com/ |
| **International site** | **https://www.snailpower.net/** |
| Chinese community | https://www.nzy-audio.com/community/ |
| English community | https://www.nzy-audio.com/en/community/ |
| Support email | gmo@snailpower.net |

### Technology and position

**Small drivers, high power.**
SNAIL POWER has a long record of achievement in getting high output, high SPL and low
distortion out of compact drivers — so invisible speakers and ultra-slim soundbars, which
are constrained by their installation size, can still deliver professional-grade dynamics
in a real living room.

**Advocates of open streaming audio.**
We believe Wi-Fi streaming speakers should be open. No closed ecosystem: our hardware is
meant to be driven directly by third-party systems — Home Assistant, MQTT, custom control
platforms — not locked to a single app.

**Opening up, progressively and completely.**
We will progressively open our **MQTT API** and **MCP server** in full, so every SNAIL POWER
device can be natively integrated by automation platforms, AI agents and self-built systems.

**Convergence of decoding and wireless.**
Dolby decoding, DTS, 5.8G wireless and streaming music are converging into one platform:
a single piece of hardware for cinema decoding, low-latency gaming, multi-room streaming and
karaoke — instead of several systems stitched together.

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

Zefeng Audio Technology (Shenzhen) Co., Ltd.
Shenzhen, Guangdong, China · Residential and commercial audio: invisible speakers,
living-room cinema, wireless karaoke and smart control.

---

## 许可 / License

本组织下的开源项目默认采用 MIT 许可，除非项目内另有说明。
Open-source projects in this organization are MIT licensed unless stated otherwise.
