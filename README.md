# HolyArrs for TerraMaster TOS 7 (`holyarrs-outkastm`)

**HolyArrs** is an all-in-one, lightweight self-hosted media automation suite written in Go that replaces Sonarr, Radarr, Lidarr, Bazarr, Prowlarr, and Seerr/Overseerr in a single compact container — handling TV shows, movies, music, subtitles, requests, quality rules, indexers, and download client integration — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Unified Media Stack:** Combines media discovery (*Explore* with trailers and ratings), user requests, quality rules, subtitle fetching, release calendar, and download automation into a single web UI and login.
- **Broad Ecosystem Integration:** Works with qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd, and NZBGet downloaders; Plex, Jellyfin, Emby, Kodi, and Navidrome/Subsonic media servers; built-in, Torznab, Newznab, Prowlarr, and Jackett indexers; plus migration/import from existing `*arr` apps.
- **Encrypted Credentials & Lightweight Footprint:** Encrypts stored passwords and API keys using a local master key (`holyarrs.key`), runs from a minimal no-shell container image (~20 MB), and includes built-in diagnostics (`/holyarrs doctor`) and health checks (`/holyarrs -healthcheck`).

## First-Time Setup & Login

1. Open **TOS App Center** and install **HolyArrs** (`holyarrs-outkastm`).
2. Immediately launch HolyArrs from the TOS 7 desktop or navigate to `http://NAS_IP:6262` and **create the owner account**. There is no default password — whoever visits the setup page first becomes the owner.
3. Follow the guided setup wizard to configure your library folders (`/movies`, `/tv`, `/music`, `/downloads`), download client, and indexers (or import existing settings via **Settings > Import from Old Apps**).
4. **Back Up Your Master Key:** Stored passwords and API keys are encrypted with `/config/holyarrs.key`, which is excluded from regular backups. Open **Settings > Backups > Download key kit** and store a copy safely.
5. **Remote Access:** Do not forward port `6262` directly on your router; use a VPN (e.g., Tailscale) or an HTTPS reverse proxy for external access.

## Port, Storage & Permissions

- **WebUI URL:** `http://NAS_IP:6262` (Host port `6262` -> Container port `6262`, HTTP)
- **Container Image:** `holyarrs/holyarrs:1.4.5` from **Docker Hub (`hub.docker.com`)** (multi-arch `linux/amd64`, `linux/arm64`, `linux/arm/v7`)
- **Persistent Data Mounts:**
  - `/config` -> `/config:rw` (SQLite database, settings, `holyarrs.key`, backups, and logs — keep on local NAS disk, never a network share)
  - `/downloads` -> `/downloads:rw` (Download client directory)
  - `/movies` -> `/movies:rw` (Movies library directory)
  - `/tv` -> `/tv:rw` (TV shows library directory)
  - `/music` -> `/music:rw` (Music library directory)
- **Container User:** Runs as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure your mounted NAS folders grant read/write permissions to UID/GID `1000:1000` so HolyArrs can create folders and import media files.
- **Using Existing NAS Shared Folders:** TOS 7 App Center maps all Docker package mounts under `/Volume<N>/DockerAppData/holyarrs-outkastm/` by default and does not bind TNAS shared folders directly during install. If your movies, TV shows, music, or downloads already live in existing NAS shared folders (e.g., `/Volume1/Movie` or `/Volume1/Downloads`), open **TOS Docker / Container Manager** after installation and remap the `/downloads`, `/movies`, `/tv`, and `/music` container mounts to those host folders (ensuring UID/GID `1000:1000` has read/write access).

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`holyarrs-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch container image `holyarrs/holyarrs:1.4.5` published on **Docker Hub (`hub.docker.com`)** by **CoderLuii / HolyArrs**. The maintainer does not modify the upstream container image, does not operate any backend servers for HolyArrs, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
HolyArrs runs locally on your TerraMaster NAS. Your media library database, user accounts, requests, quality rules, encrypted credentials (`holyarrs.key`), backups, and logs are stored strictly inside your local `/config` volume and mounted media directories.

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://NAS_IP:6262` (Container port `6262`, WebUI & API) | Local LAN Inbound | Local web interface, `*arr`-compatible API, and internal health checks | Required (Local only) |
| HolyArrs Metadata Server (`holyarrs.com`) | Outbound HTTPS | Supplies movie/show/music metadata, posters, trailers, and charts without requiring personal API keys (replaceable with your own metadata keys/server) | Enabled by default (Configurable) |
| User-configured Indexers & Subtitle Providers | Outbound HTTPS | Searches configured torrent/Usenet indexers (Torznab/Newznab/Prowlarr/Jackett) and subtitle sites | Optional (User-configured) |
| User-configured Downloaders, Media Servers & Alerts | LAN / Outbound | Communicates with qBittorrent/SABnzbd/etc., Plex/Jellyfin/Emby, and Discord/Telegram/ntfy/Gotify/Pushover/email/webhooks | Optional (User-configured) |
| Add-on Repositories (`github.com/HolyArrs/*`) | Outbound HTTPS | Installs optional plugins, themes, language packs, or signed indexer lists when requested by the user | Optional (Opt-in) |

No advertising SDKs or maintainer telemetry are bundled in this package.

### 4. Data Retention & Deletion
All configuration, databases, and encryption keys remain on your NAS under `/config`, while media files remain in your mounted library folders. You can erase all application data at any time by uninstalling the package and removing its `DockerAppData` directories.

### 5. Security Measures
- Runs strictly as unprivileged non-root user `1000:1000` inside a minimal no-shell container image (`~20 MB`) with a native built-in healthcheck binary (`/holyarrs -healthcheck`).
- No `privileged` mode and no `host` networking.
- All stored passwords and third-party API keys are encrypted at rest using `/config/holyarrs.key`.

## Part 2: Upstream Open-Source Software License

HolyArrs is free and open-source software licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**.

- **License Text:** <https://github.com/HolyArrs/HolyArrs/blob/main/LICENSE>
- **Source Code:** <https://github.com/HolyArrs/HolyArrs>

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. Commercial licensing inquiries are handled directly by the upstream author (`support@HolyArrs.com`).

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/holyarrs-docker>
- **Upstream Website & Docs:** <https://holyarrs.com/> / <https://docs.HolyArrs.com>
- **Upstream Project & Issue Tracker:** <https://github.com/HolyArrs/HolyArrs>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`holyarrs-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于上游作者 **CoderLuii / HolyArrs** 发布于 **Docker Hub（`hub.docker.com`）** 的官方多架构镜像 `holyarrs/holyarrs:1.4.5` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
HolyArrs 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有媒体库数据库、用户账号、求片请求、画质规则、加密凭据（`holyarrs.key`）、备份及日志均仅保存在您本地的 `/config` 与媒体挂载目录中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://NAS_IP:6262`（容器端口 `6262`，WebUI 与 API） | 局域网本地入站 | 本地网页管理界面、兼容 `*arr` API 及内置健康检查 | 必需（仅本地） |
| HolyArrs 元数据服务器（`holyarrs.com`） | 出站 HTTPS | 提供影视与音乐元数据、海报、预告片及榜单，无需自备 API Key（也可切换为自建或自定义密钥） | 默认启用（可配置） |
| 用户配置的索引器与字幕站点 | 出站 HTTPS | 向用户自行添加的 Torznab/Newznab/Prowlarr/Jackett 索引器及字幕站检索资源 | 可选（用户配置） |
| 用户配置的下载器、媒体服务器与通知渠道 | 局域网 / 出站 | 与 qBittorrent/SABnzbd 等下载器、Plex/Jellyfin/Emby 及 Discord/Telegram/Webhook 通信 | 可选（用户配置） |
| 插件与扩展仓库（`github.com/HolyArrs/*`） | 出站 HTTPS | 仅在用户主动安装插件、主题、语言包或索引列表时访问 | 可选（手动触发） |

本应用不包含任何广告 SDK 或维护者遥测组件。

### 4. 首次设置与数据保留
- 首次安装后请立即访问 `http://NAS_IP:6262` 创建管理员账号（无默认密码，首位访问者将成为管理员）。
- 请通过 **Settings > Backups > Download key kit** 妥善备份 `/config/holyarrs.key` 主密钥。
- 请勿在路由器上直接映射 6262 端口，远程访问请使用 VPN 或 HTTPS 反向代理。
- **关联现有 NAS 共享文件夹：** TOS 7 应用中心默认将 Docker 应用的挂载目录映射至 `/Volume<N>/DockerAppData/holyarrs-outkastm/` 下。如果您的影视、音乐或下载文件已存放在现有 NAS 共享文件夹（例如 `/Volume1/Movie` 或 `/Volume1/Downloads`），可在安装完成后前往 **TOS Docker / 容器管理器** 手动将 `/downloads`、`/movies`、`/tv`、`/music` 重新映射到对应的宿主机路径，并确保 UID/GID `1000:1000` 拥有读写权限。
- 卸载应用并清理其 `DockerAppData` 目录即可彻底删除全部配置数据。

### 5. 安全措施
- 容器基于极简无 Shell 镜像，严格以非 root 用户 `1000:1000` 运行，使用内置二进制 `/holyarrs -healthcheck` 执行健康检查，不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 所有保存的密码与 API 密钥均通过 `/config/holyarrs.key` 加密存储。

## 第二部分：上游开源软件许可

HolyArrs 为自由开源软件，采用 **GNU Affero 通用公共许可证 v3.0（`AGPL-3.0-only`）** 发布。

- **完整许可证文本：** <https://github.com/HolyArrs/HolyArrs/blob/main/LICENSE>
- **上游源代码仓库：** <https://github.com/HolyArrs/HolyArrs>

本程序按“原样”发布，不附带任何明示或暗示的担保，详情请参阅 GNU Affero General Public License v3.0 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/holyarrs-docker>
- **上游官方网站与文档：** <https://holyarrs.com/> / <https://docs.HolyArrs.com>
- **上游项目与问题反馈：** <https://github.com/HolyArrs/HolyArrs>
