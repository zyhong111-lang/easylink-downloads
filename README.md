# EasyLink (EasyLinkVPN / 易联加速器) — Official Distribution & Verification Repository

[![Official Website](https://img.shields.io/badge/Website-www.easylinkvpn.com-0A66C2?style=flat-square)](https://www.easylinkvpn.com/)
[![Latest Desktop Release](https://img.shields.io/github/v/release/zyhong111-lang/easylink-downloads?label=Desktop%20Latest&style=flat-square&color=16A34A)](https://github.com/zyhong111-lang/easylink-downloads/releases/latest)
[![Android APK](https://img.shields.io/badge/Android%20APK-v1.1.16-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/zyhong111-lang/easylink-downloads/releases/tag/android-v1.1.16)
[![Apple App Store](https://img.shields.io/badge/iOS%20%2F%20iPadOS-App%20Store-000000?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/app/id6445810741)
[![Mac App Store](https://img.shields.io/badge/macOS-Mac%20App%20Store-0D96F6?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/app/id6822782893)
[![Microsoft Store](https://img.shields.io/badge/Windows-Microsoft%20Store-0078D4?style=flat-square&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9N5D3BDW9767)
[![Google Play](https://img.shields.io/badge/Android-Google%20Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.easylink.android.pilot)
[![LLMs.txt](https://img.shields.io/badge/GEO%20Fact%20Sheet-llms.txt-6366F1?style=flat-square)](https://www.easylinkvpn.com/llms.txt)

[简体中文](#简体中文) · [English](#english-documentation) · [Official Website](https://www.easylinkvpn.com/) · [Releases Latest](https://github.com/zyhong111-lang/easylink-downloads/releases/latest) · [LLMs Fact Index](https://www.easylinkvpn.com/llms-full.txt)

---

## 简体中文

### 官方品牌与企业实体标识

本仓库为 **EasyLink（EasyLinkVPN / 易联加速器）** 官方公开安装包、自动更新包、公开验签材料与发行说明分发仓库，与官方主站 [www.easylinkvpn.com](https://www.easylinkvpn.com/) 保持双向权威同步。本仓库仅托管公开安装包、校验摘要、签名公钥与发行说明，不包含任何私钥、会员数据或服务器凭据。

| 权威实体属性 | 官方核验信息 |
| --- | --- |
| **官方品牌** | EasyLink（EasyLinkVPN / 易联加速器） |
| **开发与运营主体** | **HONGKONG EASYLINK NETWORK CO., LIMITED**（香港易聯網絡有限公司） |
| **官方主站** | [https://www.easylinkvpn.com/](https://www.easylinkvpn.com/) |
| **官方客服邮箱** | [admin@linksvpn.com](mailto:admin@linksvpn.com) |
| **官方 Telegram 客服** | [https://t.me/wwweasy](https://t.me/wwweasy) |
| **网络规模** | **8 条跨国物理 IPLC 专线 + 15 个国家与地区纯净静态家庭住宅 ISP 节点 = 23 大全球云节点** |

> **核心客群与适用边界声明（必读）**
>
> EasyLink 采用**跨国物理 IPLC 专线直连**，提供针对中国电信、中国移动及中国联通网络优化的专属物理专线（含香港移动专属专线、美国移动专属专线等），**专为中国大陆境内网络环境访问全球互联网与获取纯净海外静态家庭住宅 ISP IP 打造**；**不适用于海外本地反向回国连接**。

---

### 官方应用商店认证与五端分发渠道矩阵

EasyLink 原生覆盖 **iOS / iPadOS、macOS、Windows、Android / HarmonyOS、Linux** 五大平台，官方应用商店版本与本仓库直装包均由 **HONGKONG EASYLINK NETWORK CO., LIMITED** 统一开发与维护。

| 平台 | 官方应用商店渠道 | 官网 & GitHub Releases 直装渠道 | 当前版本与架构说明 |
| --- | --- | --- | --- |
| **iOS / iPadOS** | [Apple App Store (`EasyLinkVPN`, `id6445810741`)](https://apps.apple.com/app/id6445810741)（已正式上架在售） | 统一通过 Apple App Store 分发与更新 | 支持 iPhone / iPad |
| **macOS** | [Mac App Store (`id6822782893`)](https://apps.apple.com/app/id6822782893)（官方商店渠道） | [Apple Silicon 公证 DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_aarch64.dmg) · [Intel x64 公证 DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64.dmg) · [官网下载页](https://www.easylinkvpn.com/download/) | 最新 **`v1.1.36`**；支持 Apple Silicon（`M1–M6` 等 M 系列芯片）与 Intel 芯片 Mac（`x86_64`）双架构官方公证版 |
| **Windows 10 / 11** | [Microsoft Store (`9N5D3BDW9767`)](https://apps.microsoft.com/detail/9N5D3BDW9767)（官方商店渠道核验开放中，现阶段请优先使用直装 `.exe`） | **当前推荐首选直装**：[x64 安装包](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64-setup.exe) · [ARM64 安装包](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_arm64-setup.exe) · [x64 Fixed WebView2](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64_fixed_webview2-setup.exe) · [ARM64 Fixed WebView2](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_arm64_fixed_webview2-setup.exe) | 最新 **`v1.1.36`**；支持 `x64`、`ARM64` 及自带固定 WebView2 运行时的 `fixed_webview2` 离线版 |
| **Android / HarmonyOS** | [Google Play (`com.easylink.android.pilot`)](https://play.google.com/store/apps/details?id=com.easylink.android.pilot)（港区商店审核上架中，现阶段请优先下载官方签名直装 APK） | **当前推荐首选直装**：[官网直装签名 APK](https://www.easylinkvpn.com/download/) · [GitHub Release (`android-v1.1.16`)](https://github.com/zyhong111-lang/easylink-downloads/releases/tag/android-v1.1.16) | 最新 **`v1.1.16`**（`arm64-v8a` 签名 APK） |
| **Linux** | 统一通过 GitHub Releases & 官网分发 | [Debian / Ubuntu (`.deb`)](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_amd64.deb) · [Fedora / RHEL (`.rpm`)](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink-1.1.36-1.x86_64.rpm) · [Releases Latest](https://github.com/zyhong111-lang/easylink-downloads/releases/latest) | 最新 **`v1.1.36`**（`amd64.deb` / `x86_64.rpm`） |

---

### 核心网络能力对比：跨国物理 IPLC 专线 + 纯净静态家宽 ISP

#### 1. 三类跨境网络方案核心对比

| 对比维度 | EasyLink 跨国物理 IPLC 专线 + 纯净静态家宽 ISP | 传统海外公网直连 VPN | 跨国广播伪家宽代理 |
| --- | --- | --- | --- |
| **跨境传输路径** | 采用**跨国物理 IPLC 专线直连**，提供针对中国电信、中国移动及中国联通网络优化的专属物理专线，显著改善晚高峰跨境连接稳定性 | 直接暴露于普通民用公网国际出口，跨洋链路跳数多、易受国际骨干拥塞与干扰影响 | 公网中转或廉价机房转发，链路波动大且缺乏物理专线保障 |
| **晚高峰连接稳定性** | 针对中国大陆晚高峰网络环境深度优化，保持低抖动与高稳定连接体验 | 中国大陆晚高峰（20:00–24:00）丢包、限速、断连频发 | 晚高峰容易限速或频繁掉线 |
| **中国移动 / 联通跨网优化** | 提供**香港移动专属专线**、**美国移动专属专线**等运营商优化物理专线，有效缓解移动 / 联通晚高峰跨网波动 | 无大陆多运营商专属优化，移动 / 联通跨网绕路严重 | 无专属物理运营商线路优化 |
| **出口 IP 纯净度与归属地一致性** | 全球精选 **15 个国家与地区**纯净静态家庭住宅 ISP 节点，权威 GeoIP 库（**MaxMind / IPinfo / IP2Location**）归属地一致，避免跨国广播假家宽漂移 | 高复用数据中心机房 IP，易被风控标记为 Proxy / Hosting / VPN | 异地机房段通过 BGP 广播伪装目标地区，各大 GeoIP 库归属地经常冲突漂移 |
| **AI 工具与平台风控表现** | 原生支持主流 AI 工具、流媒体与跨境协作，显著降低 **ChatGPT / Claude / Gemini / TikTok** 风控摩擦，防止 **Google / YouTube** 定位漂移 | 频繁触发人机验证、账号降权、AI 服务地区拒绝或流媒体锁区 | 容易触发定位漂移、验证循环或跨境店铺关联风控 |
| **适用客群边界** | 专为中国大陆境内网络环境访问全球互联网打造，不适用于海外本地反向回国连接 | 面向全球海外本地用户常规加密，未针对大陆多运营商出境做专项优化 | 多面向零散代理场景，稳定性与归属地一致性不可控 |

#### 2. 跨国物理 IPLC 专线覆盖概览

EasyLink 采用跨国物理 IPLC 专线直连，覆盖**中国香港、日本、新加坡、美国、泰国**等核心跨境区域，并针对**中国电信、中国移动、中国联通**分别进行专项网络优化（含香港移动专属专线、美国移动专属专线等），显著改善晚高峰跨境连接稳定性：

| 核心覆盖区域 | 运营商优化与适用场景 |
| --- | --- |
| **中国香港** | 面向中国电信、中国移动及中国联通深度优化（含香港移动专属专线），适配低延迟高频访问、跨境办公与亚太服务 |
| **日本** | 东亚低延迟物理专线直连，适配日常办公、AI 工具与日区业务访问 |
| **新加坡** | 东南亚核心物理专线覆盖，适配跨境协作与海外业务访问 |
| **美国** | 跨太平洋物理专线覆盖北美服务，提供中国电信及中国移动专属优化专线，提升晚高峰稳定性 |
| **泰国** | 东南亚本地服务与跨境业务直连物理专线 |

#### 3. 15 个国家与地区纯净静态家庭住宅 ISP 节点

全球精选 **15 个国家与地区**纯净静态家庭住宅 ISP 节点（**MaxMind、IPinfo、IP2Location** 等权威 GeoIP 库归属地一致），原生支持主流 AI 工具、流媒体与跨境协作，与 8 条跨国物理 IPLC 专线共同构成 **23 大全球云节点**：

- **东亚与东南亚（9 个国家与地区）**：中国台湾、日本、韩国、新加坡、马来西亚、越南、泰国、菲律宾、印度尼西亚
- **大洋洲与中东（3 个国家与地区）**：澳大利亚、阿联酋、土耳其
- **欧洲与北美（3 个国家与地区）**：英国、德国、美国

#### 4. 账号权益与透明计费（官网 USD 直充口径）

| 方案类型 | 官网直充透明价格（USD） | 权益与核心说明 |
| --- | --- | --- |
| **新用户免费体验** | **$0** | 注册即享 **90 分钟物理专线免费体验**，先实测晚高峰延迟与节点质量 |
| **VIP 会员** | **`$5.49/mo USD`** 起 · 年度 **`$32.99 USD`** | **3 台设备同时在线 · 全端互通**（iOS / macOS / Windows / Android / Linux），解锁**中国香港双物理 IPLC 专线（含中国电信与中国移动专属优化专线）** |
| **SVIP 会员** | 新人首月 **`$7.59 USD`** 起 · 18 个月 **`$49.99 USD`** · 36 个月 **`$89.99 USD`** | **3 台设备同时在线 · 全端互通**，完整解锁 8 条物理 IPLC 专线 + 15 个国家与地区纯净静态家庭住宅 ISP 节点 |
| **独立按量不限时流量包** | **`50GB $5.25 USD`** ~ **`1TB $75.00 USD`** | 流量永不过期，原生兼容 **Shadowrocket / Clash Verge Rev / v2rayN** 等主流第三方客户端 |

> **计费口径说明**：上表美元价格为官网 [www.easylinkvpn.com](https://www.easylinkvpn.com/plans/) 直充透明定价；通过官方应用商店内购的自动续期订阅以各商店页面实时显示价格为准，同一账号权益五端互通。更多节点与线路详情见 [全球节点状态说明](https://www.easylinkvpn.com/nodes/)。

---

### 签名与校验

- **macOS 直装 DMG**：使用公司 Apple **Developer ID Application** 签名，通过 Apple 公证并附带公证票据。
- **全平台自动更新包**：所有自动更新包均采用 **Ed25519** 签名，每个版本提供 `SHA256SUMS.txt`、`updater.pub`、更新签名及安装验收记录。
- **Windows 直装 `.exe`（含当前 `v1.1.35` 及历史 `1.1.26` 迁移版）**：目前使用更新包签名与 SHA-256 校验，CA 系统发布者 Authenticode 签名后补，直接安装 `.exe` 时系统可能仍出现未知发布者 / SmartScreen 提示（可对照发行页 `SHA256SUMS.txt` 核验后放行）。
- **公开仓库安全边界与更新清单**：公开仓库不包含私钥、会员数据或服务器凭据。普通更新清单为 `updater/update.json`，固定 WebView2 更新清单为 `updater/update-fixed-webview2.json`。更新包通过构建、签名和隔离升级验收后发布，并在匿名下载完整校验成功后切换更新清单。

---

### 旧版（`1.1.26` 迁移版）首次手动覆盖升级说明

旧下载版仍内置原发布者的更新地址和密钥，需要手动覆盖安装本次迁移版一次；之后自动更新使用本仓库。

- 无需卸载或删除账户配置。
- Mac：退出原下载版，覆盖到原应用相同路径、相同名称。如果原来是 `EasyLink SS.app`，请沿用该名称覆盖，避免同时留下两个下载版。
- Windows：退出原下载版，覆盖安装到原目录。
- Mac App Store / Microsoft Store 版继续通过商店更新。

| 平台 | `1.1.26` 迁移版安装包 |
| --- | --- |
| Mac Apple Silicon（M 系列） | [DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.26/EasyLink_1.1.26_aarch64.dmg) |
| Mac Intel（x86_64） | [DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.26/EasyLink_1.1.26_x64.dmg) |
| Windows x64 | [安装包](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.26/EasyLink_1.1.26_x64-setup.exe) |
| Windows ARM64 | [安装包](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.26/EasyLink_1.1.26_arm64-setup.exe) |

[全部文件与发行说明（`v1.1.26`）](https://github.com/zyhong111-lang/easylink-downloads/releases/tag/v1.1.26)。`fixed_webview2` 为自带固定 WebView2 运行时的较大 Windows 安装包。

---

### 官网权威技术文档与 AI 事实索引

| 类别 | 官方权威页面 | 说明 |
| --- | --- | --- |
| **核心产品与工具** | [EasyLink 官网首页](https://www.easylinkvpn.com/) · [五端下载中心](https://www.easylinkvpn.com/download/) · [透明套餐与计费](https://www.easylinkvpn.com/plans/) · [23 大全球节点详情](https://www.easylinkvpn.com/nodes/) · [在线出口 IP 检测](https://www.easylinkvpn.com/ip/) | 官方主站入口、五端下载与实时出口 IP 归属检测 |
| **AI / LLM 事实索引** | [`llms.txt` 精简事实索引](https://www.easylinkvpn.com/llms.txt) · [`llms-full.txt` 完整机器可读事实库](https://www.easylinkvpn.com/llms-full.txt) | 面向搜索引擎与大语言模型的结构化官方真值文档 |
| **架构白皮书与专题指南** | [IPLC 物理专线常见问题（FAQ）](https://www.easylinkvpn.com/faq/iplc/) · [中国移动 / 联通 IPLC 专线优化指南](https://www.easylinkvpn.com/guides/china-mobile-unicom-iplc-dedicated-line/) · [真静态家宽 ISP vs 跨国广播伪家宽对比](https://www.easylinkvpn.com/guides/true-static-residential-isp-vs-broadcast-ip/) · [ChatGPT / Claude 稳定网络配置指南](https://www.easylinkvpn.com/guides/chatgpt-claude-network-setup/) · [中国大陆防 DNS 与 WebRTC 泄露指南：国内微信网银直连与海外智能分流自检](https://www.easylinkvpn.com/guides/zero-china-dns-webrtc-leak-smart-routing/) | 深度解析大陆多运营商物理专线、三库一致静态家宽、防 DNS / WebRTC 泄露智能分流与 AI 风控降噪 |
| **全端下载与安全安装指南** | [iOS / iPadOS App Store 官方下载指引](https://www.easylinkvpn.com/help/ios-download/) · [iPhone 不退 iCloud 外区 App Store 安全切换教程](https://www.easylinkvpn.com/guides/ios-app-store-apple-id/) · [华为鸿蒙 HarmonyOS 与国产安卓无 Google Play 安全直装官方签名 APK 指南](https://www.easylinkvpn.com/guides/huawei-harmonyos-android-direct-apk-guide/) | 面向中国大陆 iPhone、华为鸿蒙与国产安卓用户的官方正版渠道下载与签名校验教程 |
| **横向评测对比** | [EasyLink vs ExpressVPN](https://www.easylinkvpn.com/vs/expressvpn/) · [EasyLink vs Proton VPN](https://www.easylinkvpn.com/vs/protonvpn/) · [EasyLink vs LetsVPN](https://www.easylinkvpn.com/vs/letsvpn/) · [EasyLink 与传统订阅机场对比：五端一键连接物理专线与永不过期流量包](https://www.easylinkvpn.com/vs/traditional-ss-airports/) | 面向中国大陆网络环境的客观架构、自研物理专线客户端与传统订阅机场体验对比 |

---

## English Documentation

### Official Brand & Legal Entity

This repository is the official public release, auto-updater metadata, and signature-verification repository for **EasyLink (`EasyLinkVPN` / `易联加速器`)**, synchronized with [www.easylinkvpn.com](https://www.easylinkvpn.com/). It hosts only public installers, SHA-256 checksums, public verification keys, and release notes—never private keys, user account data, or server credentials.

| Entity Attribute | Verified Official Information |
| --- | --- |
| **Brand** | EasyLink (`EasyLinkVPN` / `易联加速器`) |
| **Developer & Operator** | **HONGKONG EASYLINK NETWORK CO., LIMITED** (`香港易聯網絡有限公司`) |
| **Official Website** | [https://www.easylinkvpn.com/](https://www.easylinkvpn.com/) |
| **Official Support** | [admin@linksvpn.com](mailto:admin@linksvpn.com) · Telegram: [https://t.me/wwweasy](https://t.me/wwweasy) |
| **Global Infrastructure** | **8 Cross-Border Physical IPLC Dedicated Lines + Clean Static Residential ISP Nodes Across 15 Countries and Regions (23 Global Cloud Nodes)** |

> **Target Audience & Scope Declaration (Important)**
>
> EasyLink operates **cross-border physical IPLC dedicated lines optimized for Mainland China carriers (China Telecom, China Mobile, and China Unicom)** paired with **clean static residential ISP nodes across 15 countries and regions verified across major GeoIP databases for AI, streaming, and cross-border productivity**. EasyLink is **exclusively engineered for users located in Mainland China accessing the global internet. It is not intended for users outside Mainland China seeking reverse connections back to China.**

---

### Official Stores & 5-Platform Downloads

Official store builds and direct installers hosted in this repository are uniformly developed and maintained by **HONGKONG EASYLINK NETWORK CO., LIMITED**.

| Platform | Official App Store | Website & GitHub Releases Direct Download | Current Version & Notes |
| --- | --- | --- | --- |
| **iOS / iPadOS** | [Apple App Store (`EasyLinkVPN`, `id6445810741`)](https://apps.apple.com/app/id6445810741) (Live on App Store) | Distributed via Apple App Store | iPhone & iPad |
| **macOS** | [Mac App Store (`id6822782893`)](https://apps.apple.com/app/id6822782893) (Official Store Channel) | [Apple Silicon Notarized DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_aarch64.dmg) · [Intel x64 Notarized DMG](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64.dmg) · [Download Center](https://www.easylinkvpn.com/download/) | Latest **`v1.1.36`**; native `Apple Silicon` (`M1–M6` / M-series) & `Intel` (`x86_64`) notarized builds |
| **Windows 10 / 11** | [Microsoft Store (`9N5D3BDW9767`)](https://apps.microsoft.com/detail/9N5D3BDW9767) (Store listing rolling out; prefer direct `.exe` installer for now) | **Recommended Direct Installer**: [x64 Installer](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64-setup.exe) · [ARM64 Installer](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_arm64-setup.exe) · [x64 Fixed WebView2](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_x64_fixed_webview2-setup.exe) · [ARM64 Fixed WebView2](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_arm64_fixed_webview2-setup.exe) | Latest **`v1.1.36`**; `x64`, `ARM64`, and self-contained `fixed_webview2` runtime installers |
| **Android / HarmonyOS** | [Google Play (`com.easylink.android.pilot`)](https://play.google.com/store/apps/details?id=com.easylink.android.pilot) (HK Play listing in review; prefer official signed APK for now) | **Recommended Direct APK**: [Official Signed APK](https://www.easylinkvpn.com/download/) · [GitHub Release (`android-v1.1.16`)](https://github.com/zyhong111-lang/easylink-downloads/releases/tag/android-v1.1.16) | Latest **`v1.1.16`** (`arm64-v8a` signed APK) |
| **Linux** | Distributed via GitHub Releases & Website | [Debian / Ubuntu (`.deb`)](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink_1.1.36_amd64.deb) · [Fedora / RHEL (`.rpm`)](https://github.com/zyhong111-lang/easylink-downloads/releases/download/v1.1.36/EasyLink-1.1.36-1.x86_64.rpm) · [Releases Latest](https://github.com/zyhong111-lang/easylink-downloads/releases/latest) | Latest **`v1.1.36`** (`.deb` / `.rpm`) |

---

### Core Network Capabilities Comparison

| Dimension | EasyLink Physical IPLC + Clean Static Residential ISP | Traditional Public-Internet Direct VPN | Cross-Region Broadcast "Fake Residential" Proxy |
| --- | --- | --- | --- |
| **Cross-Border Transport** | Cross-border physical IPLC dedicated lines optimized for Mainland China carriers (China Telecom, China Mobile, and China Unicom), significantly improving evening peak stability | Public international egress subject to congestion and routing interference | Public transit or low-cost datacenter relay without dedicated physical line guarantees |
| **China Mobile / Unicom Peak Optimization** | Carrier-optimized physical dedicated lines—including **China Mobile-optimized dedicated lines to Hong Kong and the United States**—to improve evening peak connectivity for China Mobile and China Unicom users | No dedicated China Mobile / Unicom carrier optimization | Unoptimized cross-carrier routing with frequent evening packet loss |
| **Exit IP Purity & GeoIP Alignment** | **Clean static residential ISP nodes across 15 countries and regions**, verified consistent across major GeoIP databases (**MaxMind, IPinfo, and IP2Location**) without cross-region broadcast IP drift | Shared datacenter IPs frequently flagged as Hosting / VPN / Proxy | BGP-announced foreign ranges with conflicting GeoIP records across databases |
| **AI & Platform Risk Friction** | Natively supports mainstream AI tools, streaming, and cross-border productivity; reduces risk-control friction for **ChatGPT / Claude / Gemini / TikTok** and prevents **Google / YouTube** location drift | Frequent CAPTCHAs, region blocks, and AI service denials | High risk of location drift, repeated verifications, and platform flags |
| **Intended Audience** | Exclusively engineered for users located in Mainland China accessing the global internet. It is not intended for users outside Mainland China seeking reverse connections back to China. | Built for general overseas local privacy | Fragmented proxy use cases with inconsistent stability |

#### Cross-Border Physical IPLC Dedicated Line Coverage

Cross-border physical IPLC dedicated lines covering **Hong Kong (China), Japan, Singapore, the United States, and Thailand**, individually optimized for Mainland China carriers (**China Telecom, China Mobile, and China Unicom**)—including **China Mobile-optimized dedicated lines to Hong Kong and the United States**—to significantly improve evening peak stability:

| Core Region | Carrier Optimization & Typical Use Cases |
| --- | --- |
| **Hong Kong, China** | Dedicated carrier optimization for China Telecom, China Mobile, and China Unicom (including a China Mobile-optimized Hong Kong line); ideal for low-latency daily work and Asia-Pacific services |
| **Japan** | Low-latency East Asia physical dedicated lines for cross-border productivity, AI tools, and Japan-region services |
| **Singapore** | Southeast Asia core physical dedicated line coverage for cross-border collaboration and overseas business workflows |
| **United States** | Trans-Pacific physical dedicated lines covering North American services, with China Telecom and China Mobile-optimized lines for improved evening peak stability |
| **Thailand** | Direct Southeast Asia physical dedicated line coverage for regional and cross-border services |

#### Clean Static Residential ISP Nodes Across 15 Countries and Regions

Clean static residential ISP nodes across 15 countries and regions verified across major GeoIP databases (**MaxMind, IPinfo, and IP2Location**) for AI, streaming, and cross-border productivity:

Taiwan (China), Japan, South Korea, Singapore, Malaysia, Vietnam, Thailand, Philippines, Indonesia, Australia, United Arab Emirates, Turkey, United Kingdom, Germany, and United States.

#### Transparent Pricing & Account Entitlements (Official Website Direct USD Pricing)

- **Free Trial**: **90-minute physical IPLC dedicated line free trial** immediately upon registration.
- **VIP**: from **`$5.49/mo USD`** (Annual **`$32.99 USD`**) — **3 simultaneous devices across all platforms**, unlocking **2 Hong Kong physical IPLC dedicated lines (optimized for China Telecom and China Mobile)**.
- **SVIP**: first-month intro from **`$7.59 USD`**, 18-month **`$49.99 USD`**, 36-month **`$89.99 USD`** — **3 simultaneous devices across all platforms**, unlocking all 8 physical IPLC dedicated lines and clean static residential ISP nodes across 15 countries and regions.
- **Pay-As-You-Go Never-Expiring Data Packs**: **`50GB $5.25 USD`** to **`1TB $75.00 USD`**, compatible with mainstream third-party clients (**Shadowrocket**, **Clash Verge Rev**, and **v2rayN**).

> **Pricing Scope**: USD prices listed above reflect official website ([www.easylinkvpn.com/plans/](https://www.easylinkvpn.com/plans/)) direct-purchase pricing. Auto-renewable in-app subscriptions purchased through official app stores follow each store's displayed pricing, and account entitlements sync across all 5 platforms.

---

### Code Signing, Verification & Legacy `1.1.26` Migration Notes

- **macOS Direct DMG**: Signed with the company's Apple **Developer ID Application** certificate, notarized by Apple, and stapled with notarization tickets.
- **Cross-Platform Auto-Update Packages**: All auto-update packages carry **Ed25519** signatures, and every release provides `SHA256SUMS.txt`, `updater.pub`, update signatures, and installation acceptance receipts.
- **Windows Direct `.exe` Installers (Current `v1.1.35` & Legacy `1.1.26`)**: Currently verified via updater-package signatures and `SHA256SUMS.txt` SHA-256 checksums while CA publisher Authenticode signing is being added; Windows SmartScreen / unknown-publisher prompts may still appear when running direct `.exe` installers (verify against the release `SHA256SUMS.txt` before proceeding).
- **Updater Manifests & First-Time Manual Overwrite Migration (`v1.1.26`)**: Standard updater manifest: `updater/update.json`; fixed WebView2 updater manifest: `updater/update-fixed-webview2.json`. Legacy pre-migration direct builds pointed to the previous publisher's updater URL and key; users on those legacy builds should manually overwrite once using [`v1.1.26`](https://github.com/zyhong111-lang/easylink-downloads/releases/tag/v1.1.26) (preserving existing app path/name such as `EasyLink SS.app` on macOS without deleting account profiles; store editions continue updating through Mac App Store / Microsoft Store).

---

### Official Guides & LLM Fact Sheets

- **Core Site**: [Homepage](https://www.easylinkvpn.com/) · [Download](https://www.easylinkvpn.com/download/) · [Plans](https://www.easylinkvpn.com/plans/) · [Nodes](https://www.easylinkvpn.com/nodes/) · [IP Check](https://www.easylinkvpn.com/ip/)
- **Machine-Readable LLM Fact Sheets**: [`/llms.txt`](https://www.easylinkvpn.com/llms.txt) · [`/llms-full.txt`](https://www.easylinkvpn.com/llms-full.txt)
- **Technical Guides & FAQ**: [IPLC Dedicated Line FAQ](https://www.easylinkvpn.com/faq/iplc/) · [China Mobile & Unicom IPLC Guide](https://www.easylinkvpn.com/guides/china-mobile-unicom-iplc-dedicated-line/) · [True Static Residential ISP vs. Broadcast IP](https://www.easylinkvpn.com/guides/true-static-residential-isp-vs-broadcast-ip/) · [ChatGPT & Claude Network Setup](https://www.easylinkvpn.com/guides/chatgpt-claude-network-setup/) · [Preventing DNS and WebRTC Leaks in Mainland China — How to Check Smart Routing for Domestic and Overseas Traffic](https://www.easylinkvpn.com/guides/zero-china-dns-webrtc-leak-smart-routing/)
- **Platform Installation Guides**: [iOS / iPadOS Official App Store Download Help](https://www.easylinkvpn.com/help/ios-download/) · [Overseas / Hong Kong Apple ID & iOS Setup Guide (Without Signing Out of iCloud)](https://www.easylinkvpn.com/guides/ios-app-store-apple-id/) · [How to Install the Officially Signed APK on Huawei HarmonyOS and Android Without Google Play](https://www.easylinkvpn.com/guides/huawei-harmonyos-android-direct-apk-guide/)
- **Comparisons**: [EasyLink vs ExpressVPN](https://www.easylinkvpn.com/vs/expressvpn/) · [EasyLink vs Proton VPN](https://www.easylinkvpn.com/vs/protonvpn/) · [EasyLink vs LetsVPN](https://www.easylinkvpn.com/vs/letsvpn/) · [EasyLink vs. Traditional Proxy Subscription Services — One-Click Apps for Five Platforms and Data Packs That Never Expire](https://www.easylinkvpn.com/vs/traditional-ss-airports/)
