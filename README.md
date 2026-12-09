# sing-box-config

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

一份使用 TOML 格式编写、带详细中文注释的 [sing-box](https://sing-box.sagernet.org/) 配置模板（目标 **1.14.8 稳定版 / 1.15.x 兼容**），并附带基于 GitHub Pages 的纯前端在线配置生成器。

### 版本

| 项目 | 值 |
| --- | --- |
| 目标内核 | **sing-box 1.14.8**（当前稳定版）／ **1.15.x** 语义兼容 |
| 已废弃字段规避 | `tun.stack`（1.15 废弃、1.17 移除）、`rule-set.download_detour`（1.14 废弃、1.16 移除）—— 均未使用 |
| 已移除写法规避 | legacy DNS server `address`、`inbound.sniff`、`block`/`dns` 出站、TUN `inet4_address`、`geosite.db` 规则集（1.12 ~ 1.14 移除） |
| 硬校验 | `sing-box check -c config.json` 通过（校验记录见文件头注释） |
| 升级检查 | `sing-box version` → `sing-box check -c config.json`；出现 `deprecated` / `removed` 时按 [官方迁移指南](https://sing-box.sagernet.org/migration/) 与 [废弃功能列表](https://sing-box.sagernet.org/deprecated/) 对照修改 |

> 说明：sing-box 没有「配置版本号」字段，版本信息由配置文件头注释、本表格与生成器徽章共同承载，可靠校验只有 `sing-box check`。
>
> 另：官方 1.15 线目前仍为 alpha（`v1.15.0-alpha.17`），**不存在 `v1.15.1` 正式发布**；若客户端显示 1.15.1，请用 `sing-box version` 确认内核实际版本。

### 在线配置生成器

访问 **[sing-box Config Generator](https://liamlyres.github.io/sing-box-config/)**，填入你自己的节点信息即可直接将 [`sing-box-config.toml`](./sing-box-config.toml) 转换为可运行的 `config.json` 并下载。

> **隐私说明**：页面纯前端运行，所有填写的服务器地址、UUID、路径与密码均仅在浏览器本地解析与生成，不会发送到任何服务器。

### 配置特性

- **协议栈**：VLESS + WebSocket + TLS（启用 Chrome uTLS 指纹模拟）
- **入站模式**：TUN 虚拟网卡（`auto_route` + `strict_route`，支持 IPv4 / IPv6）
- **DNS 分流**：
  - 国内域名走阿里 UDP DNS（`223.5.5.5`）直连解析
  - 海外 / 流媒体 / Telegram / AI / 强制代理域名走 Google DoT（`8.8.8.8`）经代理解析，防止 DNS 污染
  - 广告域名在 DNS 与路由层双重拦截
  - 面板「全局直连 / 全局代理」模式与 DNS 联动（`clash_mode`）
  - 进程级 DNS 分流：会议 / 办公 / 系统更新类进程的域名固定走国内 DNS
- **精细分流与策略组**：
  - 自定义高优先级 `custom-force-proxy` 规则集（默认含 GitHub 域名）
  - 独立策略组：`streaming-out`（Netflix）、`telegram-out`（Telegram）、`ai-out`（OpenAI）
  - 中国大陆域名 / IP（`geosite-cn` / `geoip-cn`）及局域网流量直连
  - `auto` 自动测速组与 `proxy` 手动切换组，均开启 `interrupt_exist_connections`（换节点立即生效）
  - 进程级直连（`find_process` + `process_name`）：微信 / 腾讯会议 / ToDesk / 钉钉 / 系统更新 / Docker / kubectl 等不走代理
  - QUIC（HTTP/3）显式 `reject`：VLESS + WebSocket 不承载 UDP，提前拒绝可让浏览器立刻回落 TCP 而不是卡到超时
- **时间同步**（可选，默认注释掉）：内置 NTP 客户端 `[ntp]`。当前 VLESS + TLS 不依赖时钟，系统自带校时已够用；换 VMess / Shadowsocks-2022 或无系统校时的设备时再打开。
- **规则集下载**：6 个远程 `.srs` 规则集走 jsDelivr Fastly CDN 镜像，由显式 `http_clients`（1.14+ 写法）经代理下载
- **可视化面板**：内置 `clash_api`（`127.0.0.1:9090`），默认拉取 [MetaCubeXD](https://github.com/MetaCubeX/metacubexd) 面板，开启 `cache_file` 持久化缓存。
- **可选玩法**（配置文件内以注释形式给出）：防环路节点域名直连、局域网透明网关（53 端口 DNS 入站 + `hijack-dns`）。

### 需填写字段

| 字段 | 配置位置 | 说明 |
| --- | --- | --- |
| 服务器地址 | `outbounds[vless-ws].server` | 节点域名或 IP |
| 端口 | `outbounds[vless-ws].server_port` | 默认 `443` |
| 用户 ID | `outbounds[vless-ws].uuid` | VLESS UUID |
| TLS SNI | `outbounds[vless-ws].tls.server_name` | 通常与服务器地址一致 |
| WebSocket 路径 | `outbounds[vless-ws].transport.path` | 必须以 `/` 开头，例如 `/vless` |
| 伪装域名 | `outbounds[vless-ws].transport.headers.Host` | 通常与服务器地址一致 |
| 面板访问密码 | `experimental.clash_api.secret` | MetaCubeXD 访问密钥 |

### 手动使用

如果你不想使用网页生成器，可以直接下载 [`sing-box-config.toml`](./sing-box-config.toml)，替换文件中所有 `TODO:` 占位符后，使用任意 TOML → JSON 工具转换为 `config.json` 即可导入 sing-box 使用。

启用进程级匹配（`find_process` / `process_name`）时需要管理员权限：macOS 用 `sudo sing-box run -c config.json`，Linux 用 `sudo`。以普通用户运行时进程匹配静默失效，其余规则照常。

### 参考

- [sing-box 官方文档](https://sing-box.sagernet.org/)：字段语义与[迁移指南](https://sing-box.sagernet.org/migration/)是唯一权威
- [sing-box 新手入门教程（dun.im）](https://blog.dun.im/anonymous/sing-box-dns-proxies-routes-rules-configuration-subscription-conversion-basic-tutorial.html)：进程分流 / QUIC 处理 / 透明网关等思路来源（其 JSON 为 1.8 时代写法，本文档已按 1.14 重写）
- [sing-box-subscribe](https://github.com/Toperlock/sing-box-subscribe)：把普通机场订阅转换成 sing-box 配置
- [sing-box-examples](https://github.com/chika0801/sing-box-examples)：按协议分类的官方风格示例

---

## English

A well-commented [sing-box](https://sing-box.sagernet.org/) configuration template written in TOML (target: **1.14.8 stable / 1.15.x compatible**), paired with a client-side GitHub Pages web generator.

### Version

| Item | Value |
| --- | --- |
| Target core | **sing-box 1.14.8** (current stable) / semantically compatible with **1.15.x** |
| Deprecated fields avoided | `tun.stack` (deprecated 1.15, removed 1.17), `rule-set.download_detour` (deprecated 1.14, removed 1.16) |
| Removed syntax avoided | legacy DNS server `address`, `inbound.sniff`, `block`/`dns` outbounds, TUN `inet4_address`, `geosite.db` rule-sets (removed in 1.12 – 1.14) |
| Hard validation | `sing-box check -c config.json` passes (see the header comment of the TOML) |
| Upgrade check | `sing-box version` → `sing-box check -c config.json`; on `deprecated` / `removed`, follow the [official migration guide](https://sing-box.sagernet.org/migration/) and [deprecated feature list](https://sing-box.sagernet.org/deprecated/) |

> sing-box has no config version field, so version info lives in the TOML header, this table and the generator badge; the only reliable gate is `sing-box check`.
>
> Note: the official 1.15 line is still alpha (`v1.15.0-alpha.17`); **no `v1.15.1` release exists**. If a client reports 1.15.1, confirm with `sing-box version`.

### Online Config Generator

Open **[sing-box Config Generator](https://liamlyres.github.io/sing-box-config/)**, fill in your node parameters, and export a ready-to-use `config.json` generated directly from [`sing-box-config.toml`](./sing-box-config.toml).

> **Privacy**: The generator runs 100% locally in your browser. Your server address, UUID, WebSocket path, and secrets are never transmitted to any server.

### Features

- **Protocol**: VLESS + WebSocket + TLS with Chrome uTLS fingerprint
- **Inbound**: TUN mode (`auto_route` + `strict_route`, IPv4 / IPv6)
- **Split DNS**:
  - Chinese domains resolved directly via Alibaba DNS (`223.5.5.5`)
  - International, streaming, Telegram, AI, and forced-proxy domains resolved via Google DoT (`8.8.8.8`) through the proxy outbound
  - Ad blocking at both DNS and routing layers
  - Dashboard "global direct / global proxy" modes wired into DNS via `clash_mode`
  - Per-process DNS: meeting / office / system-update processes always use the domestic resolver
- **Routing & Selector Groups**:
  - High-priority inline `custom-force-proxy` rule set (GitHub domains by default)
  - Dedicated selector groups: `streaming-out` (Netflix), `telegram-out` (Telegram), and `ai-out` (OpenAI)
  - Direct routing for China domains/IPs (`geosite-cn` / `geoip-cn`) and private networks
  - `auto` URL-test group and `proxy` manual selector, both with `interrupt_exist_connections` (node switches apply immediately)
  - Per-process direct routing (`find_process` + `process_name`): WeChat / Tencent Meeting / ToDesk / DingTalk / system updates / Docker / kubectl bypass the proxy
  - Explicit QUIC (HTTP/3) `reject`: VLESS + WebSocket cannot carry UDP, so rejecting early makes browsers fall back to TCP instead of stalling
- **Clock sync** (optional, commented out by default): built-in NTP client via `[ntp]`. VLESS + TLS does not depend on the clock and the OS already syncs time; enable it when moving to VMess / Shadowsocks-2022 or on devices without system time sync.
- **Rule-set downloads**: six remote `.srs` rule-sets served from the jsDelivr Fastly CDN mirror, fetched through explicit `http_clients` (1.14+ syntax) via the proxy
- **Dashboard**: `clash_api` on `127.0.0.1:9090` with [MetaCubeXD](https://github.com/MetaCubeX/metacubexd) UI and `cache_file` enabled.
- **Optional extras** (shipped as comments in the config): node-domain direct rule against routing loops, and a LAN transparent gateway (port 53 DNS inbound + `hijack-dns`).

### Required Fields

| Field | Config Path | Description |
| --- | --- | --- |
| Server Address | `outbounds[vless-ws].server` | Node domain or IP |
| Port | `outbounds[vless-ws].server_port` | Defaults to `443` |
| UUID | `outbounds[vless-ws].uuid` | VLESS user ID |
| TLS SNI | `outbounds[vless-ws].tls.server_name` | Usually the same as Server Address |
| WebSocket Path | `outbounds[vless-ws].transport.path` | Must start with `/`, e.g. `/vless` |
| Host Header | `outbounds[vless-ws].transport.headers.Host` | Usually the same as Server Address |
| Dashboard Secret | `experimental.clash_api.secret` | Password for MetaCubeXD |

### Manual Usage

Download [`sing-box-config.toml`](./sing-box-config.toml), replace every `TODO:` placeholder with your values, and convert the file from TOML to JSON (`config.json`) before importing into sing-box.

Process matching (`find_process` / `process_name`) needs administrator privileges: `sudo sing-box run -c config.json` on macOS/Linux. When run as a normal user, process matching silently stops matching while every other rule keeps working.

### References

- [sing-box documentation](https://sing-box.sagernet.org/) — field semantics and the [migration guide](https://sing-box.sagernet.org/migration/) are the only authority
- [sing-box beginner tutorial (dun.im)](https://blog.dun.im/anonymous/sing-box-dns-proxies-routes-rules-configuration-subscription-conversion-basic-tutorial.html) — source of the process-splitting / QUIC / transparent-gateway ideas (its JSON is sing-box 1.8-era; this template rewrites it for 1.14)
- [sing-box-subscribe](https://github.com/Toperlock/sing-box-subscribe) — convert ordinary subscription links into sing-box configs
- [sing-box-examples](https://github.com/chika0801/sing-box-examples) — per-protocol examples in upstream style
