# sing-box-config

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

一份使用 TOML 格式编写、带详细中文注释的 [sing-box](https://sing-box.sagernet.org/)（1.12+）配置模板，并附带基于 GitHub Pages 的纯前端在线配置生成器。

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
- **精细分流与策略组**：
  - 自定义高优先级 `custom-force-proxy` 规则集（默认含 GitHub 域名）
  - 独立策略组：`streaming-out`（Netflix）、`telegram-out`（Telegram）、`ai-out`（OpenAI）
  - 中国大陆域名 / IP（`geosite-cn` / `geoip-cn`）及局域网流量直连
  - `auto` 自动测速组与 `proxy` 手动切换组
- **可视化面板**：内置 `clash_api`（`127.0.0.1:9090`），默认拉取 [MetaCubeXD](https://github.com/MetaCubeX/metacubexd) 面板，开启 `cache_file` 持久化缓存。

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

---

## English

A well-commented [sing-box](https://sing-box.sagernet.org/) (1.12+) configuration template maintained in TOML format, paired with a client-side GitHub Pages web generator.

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
- **Routing & Selector Groups**:
  - High-priority inline `custom-force-proxy` rule set (GitHub domains by default)
  - Dedicated selector groups: `streaming-out` (Netflix), `telegram-out` (Telegram), and `ai-out` (OpenAI)
  - Direct routing for China domains/IPs (`geosite-cn` / `geoip-cn`) and private networks
  - `auto` URL-test group and `proxy` manual selector
- **Dashboard**: `clash_api` on `127.0.0.1:9090` with [MetaCubeXD](https://github.com/MetaCubeX/metacubexd) UI and `cache_file` enabled.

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
