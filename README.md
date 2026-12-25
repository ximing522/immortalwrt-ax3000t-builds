# 小米 AX3000T V1（MT7981）ImmortalWrt 闭源驱动精简构建包

面向 **小米路由器 AX3000T V1（MediaTek MT7981 / Filogic 820）** 且已刷入 **MTK 112M 不死 U-Boot 分区布局（`xiaomi_mi-router-ax3000t-mtkuboot`）** 的自编译 ImmortalWrt `24.10-6.6` 固件与安全热修包仓库。

> **重要警告**：本仓库固件**仅适用于 MTK 112M 大分区（`mtkuboot` / `mtd8 "ubi" = 112 MB`）**，**严禁**刷入原厂 `stock` 分区或 OpenWrt 官方 `ubootmod` 布局的小米 AX3000T，也请勿用于 AN8855 交换芯片的新版 AX3000T V2。

---

## 一、本构建包的核心特征与特点

1. **MTK 原厂闭源无线驱动 + 全套硬件加速**
   - 基于 [`padavanonly/immortalwrt-mt798x-mtwifi`](https://github.com/padavanonly/immortalwrt-mt798x-mtwifi) 的 `openwrt-24.10-6.6` 分支与 **Linux `6.6.133`** 内核。
   - 完整集成 MTK 闭源无线驱动 **`kmod-mt_wifi`**（MT7981 新版固件，支持 160MHz、WPA3、802.11k/v/r、MU-MIMO、Beamforming、TWT）、**HNAT/PPE 硬件加速**（`kmod-mediatek_hnat`）、**WARP v2 / WED 无线硬件卸载**（`kmod-warp`），以及对应中文管理插件 `luci-app-mtwifi-cfg`、`luci-app-turboacc-mtk`、`luci-app-eqos-mtk`。
   - 已彻底排除冲突的开源 `mt76`/`mt7915e` 驱动。

2. **针对 256MB 内存深度精简（稳定不爆内存）**
   - 小米 AX3000T 物理内存仅 256MB，本构建严格去除 Docker、Samba/NAS、Aria2、qBittorrent、Transmission、Passwall、SSR-Plus 等重型组件。
   - 内置 **`zram-swap`（`lzo-rle` 压缩）** 与 `MTK_MEMORY_SHRINK` 内存优化，并内置 `tcp-bbr` 拥塞控制，长期开启 OpenClash + 全屋设备带机依然保持低负载与充裕可用内存。
   - 在 112MB UBI 大分区中，刷入 ~44MB 完整固件后仍保留约 **50MB+ 充裕 `/overlay` 可写空间**。

3. **中国大陆家庭网络开箱即用优化**
   - 默认中文 LuCI 界面（`zh-cn` + `default-settings-chn` + HTTPS 支持 `luci-ssl-openssl`）。
   - 预置 UCI 默认脚本（`99-custom-cn`）：首次启动自动设置时区 **`Asia/Shanghai`（CST-8）** 及国内 NTP 服务器（`ntp.aliyun.com`、`ntp.tencent.com`、`cn.ntp.org.cn`、`ntp.ntsc.ac.cn`）。
   - 以 **`dnsmasq-full`（含 `nftset`/`ipset`/`DNSSEC`/`DHCPv6`/`conntrack`）** 替代标准 `dnsmasq`，完整支持 `firewall4`/`nftables` 与 TPROXY。
   - 内置轻量高频实用服务：**UPnP**（`miniupnpd-nftables`）、**DDNS**（预装阿里云、DNSPod/v3、Cloudflare、华为云脚本）、**网络唤醒（WOL）**、**Web 终端（ttyd）**、`htop`、`nano`、`openssh-sftp-server`。

4. **内置 OpenClash + 预置官方 Mihomo（Meta）arm64 内核**
   - 预装完整依赖（`ruby`、`ruby-yaml`、`ip-full`、`curl`、`ca-certificates`、`kmod-tun`、`kmod-nft-tproxy` 等），并直接在 `/etc/openclash/core/clash_meta` 预置官方最新正式版 **Mihomo `linux-arm64`** 内核，刷机开机导入配置即可运行，无需联网苦等内核下载。

5. **主动移植 OpenWrt `25.12.7` 核心安全补丁（解决 `24.10` 滞后问题）**
   - OpenWrt 官方已将安全支持集中到 `25.12` 分支，而 MTK 闭源驱动 `25.12` 分支尚未适配 `ax3000t-mtkuboot`。
   - 本构建在保留稳定 `24.10-6.6` 闭源内核与驱动的同时，**主动将 OpenWrt `25.12.7` 的 `uhttpd` 与 `dnsmasq` 完整安全修复移植回本分支**，堵死 CVSS 9.8 未认证 RCE 等严重漏洞。

---

## 二、版本演进：上次编译（2026-12-19）vs 本次更新（2026-12-25）

### 上次编译内容（2026-12-19 基线版）
- **固件基础**：`padavanonly/immortalwrt-mt798x-6.6`（`openwrt-24.10-6.6`，commit `c377f2a926`），ImmortalWrt `24.10-SNAPSHOT r33659-c377f2a926`，Linux 内核 `6.6.133`。
- **核心网络组件**：
  - `uhttpd` / `uhttpd-mod-ubus`：`2025-07-06~7e64e8ba-r4`
  - `dnsmasq-full`：`2.90-r5`
  - `firewall4`：`2024.12.18~18fc0ead-r1`
- **代理与内核**：
  - `luci-app-openclash`：`0.48.002`（`master` 分支，2026-10-12）
  - 预置 Mihomo 内核：`v1.19.35`（`linux-arm64`，2026-12-12）
- **原产物参考**：`sysupgrade.bin`（41.61 MB，SHA256 `56f28a409991649ec1ab3baee655a90c30435ec78c7e171890c4c81307715101`）。

### 本次更新内容（2026-12-25 安全与组件更新版 · `v2026.12.25-sec1`）

| 组件 / 项目 | 上次版本（2026-12-19） | 本次版本（2026-12-25） | 核心更新与安全修复说明 |
|---|---|---|---|
| **`uhttpd` & `uhttpd-mod-ubus`** | `2025.07.06~7e64e8ba-r4` | **`2026.11.05~93b05e0b-r3`** | **关键安全修复**：移植 OpenWrt `25.12.7` 已修复源码（保留 `padavanonly` 原自定义补丁），修复 **GHSA-788h-w5m4-j5xv（CVSS 9.8 严重，`/ubus` 免认证 root 远程代码执行）**、**GHSA-p2hf-3hpj-hfpc（CVSS 7.5 DoS）** 以及 2026 年全年 10+ 项 `uhttpd` 越界写/请求走私/认证加固补丁，新增 `max_requests_per_source` 限流与 P-384 默认证书曲线 |
| **`dnsmasq-full`** | `2.90-r5` | **`2.93-r6`** | 同步 OpenWrt `25.12.7` 上游版本及全部 **36 项安全补丁**，修复 `CVE-2026-93007`（TCP 空闲连接耗尽）、`CVE-2026-93008`（分流 DNS 缓存投毒）及多处堆越界读写、Double-Free、UAF、DNSSEC 绕过与 TFTP 目录逃逸漏洞 |
| **`luci-app-openclash`** | `0.48.002` (`master`) | **`0.48.026`** (`dev`) | 同步至 2026-12-24 最新开发版，包含 24 个小版本累积的 Bug 修复、客户端探测优化与配置校验改进 |
| **预置 Mihomo 内核** | `v1.19.35` (2026-12-12) | **`v1.19.36`** (2026-12-24) | 升级至官方最新正式版，修复 Linux 双栈 socket 进程规则匹配遗漏、范围解析溢出等 Bug，新增 Naive 出/入站与 UoT、sudoku v2 支持 |
| **ImmortalWrt 24.10 Feeds** | 2026-12-19 快照 | **2026-12-23 最新** | `packages` (`c9704be2`) / `luci` (`ae91dc6d`) 同步上游，包含 `luci-mod-system` mount ACL 清理（`GHSA-v5f9-62c7-cw29`）与多处翻译同步 |
| **底层内核与 MTK 闭源驱动** | Linux `6.6.133` (`c377f2a9`) | Linux `6.6.133` (`c377f2a9`) | 保持与上次一致的稳定内核与闭源 `mt_wifi`/`hnat`/`warp` 驱动，确保**方案 A 热修 `.ipk` 与上次固件 100% ABI 兼容** |

---

## 三、使用指南（方案 A 原地热修 vs 方案 B 整机升级）

所有二进制构件包均发布在 **[Releases](https://github.com/ximing522/immortalwrt-ax3000t-builds/releases)** 页面。

### 方案 A：已刷入 2026-12-19 固件，免重刷原地热修（推荐，最快）

从 Release 下载 `hotfix-ipk` 中的 `.ipk` 文件上传到路由器 `/tmp/` 目录，SSH 登录执行：

```sh
# 1. 必装：修复 uhttpd CVSS 9.8 严重漏洞（GHSA-788h-w5m4-j5xv）
opkg install /tmp/uhttpd_2026.11.05~93b05e0b-r3_aarch64_cortex-a53.ipk \
             /tmp/uhttpd-mod-ubus_2026.11.05~93b05e0b-r3_aarch64_cortex-a53.ipk
/etc/init.d/uhttpd restart

# 2. 推荐：升级 dnsmasq-full（2.93-r6，含 36 项安全补丁）
opkg install /tmp/dnsmasq-full_2.93-r6_aarch64_cortex-a53.ipk
/etc/init.d/dnsmasq restart

# 3. 可选：升级 OpenClash 插件至 0.48.026（原配置会自动保留）
opkg install /tmp/luci-app-openclash_0.48.026_all.ipk
```

> **Mihomo 内核升级**：在 LuCI 后台进入 **服务 → OpenClash → 插件设置 → 版本更新**，点击更新 **Meta 内核** 至 `v1.19.36` 即可。

### 方案 B：刷入完整新固件包

| 文件名 | 大小 | 适用场景 |
|---|---|---|
| `immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-mtkuboot-squashfs-sysupgrade.bin` | 43.44 MB | **日常 LuCI / `sysupgrade` 升级首选**（从 2026-12-19 同分支固件升级可保留配置；从 21.02 等跨大版本升级务必取消“保留配置”） |
| `immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-mtkuboot-squashfs-factory.bin` | 45.88 MB | **MTK 112M 不死 U-Boot Web 界面直刷/救砖用**（全清分区） |
| `immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-mtkuboot-initramfs-kernel.bin` | 38.20 MB | **内存临时引导/救砖过渡镜像**（断电不保存，平时无需使用） |

- 默认管理地址：`http://192.168.6.1`（用户名 `root`，默认无密码；首次进入请第一时间设置管理员密码）。

---

## 四、最新构建元数据

本仓库 `builds/2026-12-25/` 目录留存了完整的 `config.buildinfo`、`feeds.buildinfo`、`version.buildinfo` 与 `SHA256SUMS.txt`，便于追溯与复现编译。
