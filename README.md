# vless-all-in-one

[![Version](https://img.shields.io/badge/version-v3.5.5-blue)](https://github.com/ReiGao/vless-all-in-one/commits/main)
[![Platform](https://img.shields.io/badge/platform-Debian%20%7C%20Ubuntu%20%7C%20CentOS%20%7C%20Alpine-lightgrey)](#系统要求)

多协议代理服务端一键部署与管理脚本。菜单式操作，支持 15 种协议共存、多用户管理、流量统计、订阅服务、回落分流，协议实现版本安装时自动从各官方渠道获取最新版。

> 仓库同时保留 `vless-server.remote.sh`（同版本号的原始副本，流量查询使用较早的 `eval` 拼接写法），日常部署请以 `vless-server.sh` 为准。

## 支持协议

| # | 协议 | 实现 | 说明 |
|---|------|------|------|
| 1 | VLESS + Reality | Xray-core | 推荐，抗封锁，无需域名 |
| 2 | VLESS + Reality + XHTTP | Xray-core | 多路复用 |
| 3 | VLESS + WS + TLS | Xray-core | CDN 友好，可作回落 |
| 4 | VMess + WS | Xray-core | 回落分流/免流 |
| 5 | VLESS-XTLS-Vision | Xray-core | 支持回落 |
| 6 | SOCKS5 | Xray-core | 本地/内网穿透场景 |
| 7 | Shadowsocks 2022 | Xray-core | 新版加密，需时间同步 |
| 8 | Hysteria2 | sing-box | UDP 高速 |
| 9 | Trojan | Xray-core | 支持回落 |
| 10 | Trojan + WS | Xray-core | WebSocket+TLS，支持 CDN 转发 |
| 11 | Snell v4 | Surge 官方二进制 | Surge 专属 |
| 12 | Snell v5 | Surge 官方二进制 | Surge 专属 |
| 13 | AnyTLS | anytls-go | 新协议 |
| 14 | TUIC v5 | sing-box | UDP 高速 |
| 15 | NaiveProxy | Caddy + forwardproxy | 浏览器指纹伪装 |

> 各协议安装/更新时均实时从其官方渠道查询最新版本（如 Snell 取自 Surge 官方
> release notes、AnyTLS 取自 anytls-go GitHub Releases），无需随脚本升级协议版本。

## 系统要求

- Root 权限
- **Bash 4.0+**（脚本启动时自检，低于 4.0 直接退出）
- Debian 11+ / Ubuntu 20.04+ / CentOS 8+ / Alpine（systemd 或 OpenRC）
- 建议内存 512MB 以上
- VLESS-WS / VMess-WS / Trojan / Trojan-WS / NaiveProxy 的订阅功能需要域名与证书；VLESS-Reality / Snell 等无需域名

## 快速开始

```bash
wget -O vless-server.sh https://raw.githubusercontent.com/ReiGao/vless-all-in-one/main/vless-server.sh && chmod +x vless-server.sh && bash vless-server.sh
```

安装任一协议后，脚本会自动把自身复制为快捷命令 `vless`，之后在任意目录输入 `vless` 即可打开管理菜单。

## 主菜单功能

| 菜单 | 功能 |
|------|------|
| 1 | 安装新协议（多协议共存） |
| 2 | 核心版本管理（Xray / Sing-box，稳定版/测试版/指定版本） |
| 3 | 卸载指定协议 |
| 4 | 用户管理（多用户 / 流量 / 到期通知） |
| 5 | 查看协议配置 |
| 6 | 订阅服务管理 |
| 7 | 管理协议服务（启动/停止/重启/端口修改） |
| 8 | 分流管理（回落后备线路） |
| 9 | CF Tunnel (Argo) |
| 10 | BBR 网络优化 |
| 11 | 查看运行日志 |
| 12 | 检查脚本更新 |
| 13 | 完全卸载 |

## REALITY 客户端兼容性（内核版本锁定）

Xray **≥ 26** 的 REALITY 服务端会在握手阶段检查 ClientHello 是否携带
`X25519MLKEM768` 密钥共享；只发纯 X25519 的客户端会被判定为非授权流量、
回落到落地站，客户端侧表现为 `REALITY authentication failed`。

这个开关无法写进 `vless://` 分享链接（它属于 mihomo 的私有扩展），因此：

- **mihomo 系客户端**（Clash Verge / ClashX Meta / FlClash …）
  节点需要补一行：`reality-opts.support-x25519mlkem768: true`
- **Surge / Shadowrocket / sing-box / Xray 客户端**：新版已默认携带，无需改动
- **需要兼容老客户端时**：把服务端内核锁定到 **v25.6.8**

菜单路径：`2 核心版本管理` → `5 内核版本锁定`，可选「锁定到 v25.6.8」「锁定到指定版本」「解除锁定」。

锁定后版本号写入 `/etc/vless-reality/xray.pin`，此后 `install_xray`
（包括菜单里的「更新 Xray」）都会优先安装锁定版本，避免一次误升级把老客户端全部打掉。

内核版本实测对照：

| 服务端 | 纯 X25519 客户端 | 携带 MLKEM 的客户端 |
|---|---|---|
| 25.3.6 | ✅ 可用 | ❌ 认证失败 |
| **25.6.8** | ✅ 可用 | ✅ 可用 |
| 26.x | ❌ 认证失败 | ✅ 可用 |

安装/升级内核后，脚本会在终端提示兼容性说明，并写出
`/etc/vless-reality/reality-client-compat.txt`，可直接发给客户端用户。

## 用最新版内核也不出事：升级防护（v3.5.5）

脚本默认仍然安装**官方最新版**内核。为了避免“一次升级把客户端全打掉”，
升级链路加了三道防护：先讲影响、再自检、出事能回滚。

### 1. 升级前闸门

目标版本 >= v26 且本机存在 REALITY 入站时，先停下来问：

```text
WARN: 目标内核 v26.3.27（>= v26）：REALITY 服务端将要求客户端发送 X25519MLKEM768
WARN:   受影响：mihomo 系（Clash Verge / ClashX Meta / FlClash）未开启 support-x25519mlkem768 的节点
WARN:   不受影响：Surge / Shadowrocket / sing-box / Xray 客户端（新版默认携带）

  1) 继续升级到 v26.3.27（最新内核 + 客户端补丁）
  2) 改为安装 v25.6.8（新旧客户端都兼容）
  3) 取消
```

选 2 会当场把内核换成兼容版本；非交互环境（cron / 自动化）默认**取消**，
避免静默打挂。确实要在自动化里继续，显式带上：

```bash
VAIO_ALLOW_CLIENT_BREAKING=1 bash vless-server.sh
```

### 2. 升级后自检 + 自动回滚

- 升级前把当前内核备份到 `/etc/vless-reality/bin/xray-<版本>.bak`（保留最近 3 份）
- 升级后执行 `xray -test -c /etc/vless-reality/config.json`
- 校验失败 → 自动恢复备份内核 + 重启 `vless-reality`，并明确报错

### 3. 客户端补丁自动生成

只要本机有 REALITY 入站，安装/升级/生成配置时会自动刷新：

| 文件 | 用途 |
|---|---|
| `/etc/vless-reality/clients/mihomo-reality.yaml` | 现成的 mihomo `proxies:` 片段，已带 `support-x25519mlkem768: true`，可直接粘进 Clash Verge |
| `/etc/vless-reality/clients/sub-store-patch.js` | Sub-Store「脚本操作」代码，给订阅里的 REALITY 节点自动补字段 |
| `/etc/vless-reality/reality-client-compat.txt` | 给人看的说明，可直接发给客户端用户 |

菜单 `2 核心版本管理 → 5 内核版本锁定 → 4` 可随时重新生成这三份产物。

## 更新脚本

- 菜单内选择「检查脚本更新」，会从本仓库拉取最新版本
- 或重新执行「快速开始」中的命令覆盖后重启菜单

## 命令行参数

```text
--sync-traffic        同步流量数据到数据库（用于定时任务）
--show-traffic        显示实时流量统计
--check-expire        检查并禁用过期用户（用于定时任务）
--setup-expire-cron   安装过期检查定时任务
--help, -h            显示帮助信息
```

## 文件位置

```text
/etc/vless-reality/                 配置与数据目录
├── config.json                     Xray/sing-box 运行配置
├── db.json                         协议与用户数据库
├── certs/                          证书目录
└── subscription/                   订阅文件
/usr/local/bin/xray                 Xray 核心
/usr/local/bin/sing-box             sing-box 核心（安装 UDP 协议后）
/usr/local/bin/vless                脚本快捷命令
vless-reality.service               代理服务（按协议命名）
vless-watchdog.service              看门狗服务
```

## 本仓库的改动

上游项目：[Zyx0rx/vless-all-in-one](https://github.com/Zyx0rx/vless-all-in-one)，本仓库为个人镜像副本，同步至 **v3.5.5**。

相对上游快照的调整：

- 脚本自更新 / 版本检查地址指向本仓库（`SCRIPT_RAW_URL` / `SCRIPT_REPO` / `REPO_URL`）
- 文件头保留上游署名与上游地址，便于回溯
- **v3.5.4 新增**：Xray 内核版本锁定（`XRAY_PIN_FILE` / 菜单 2→5），规避 REALITY 强制 MLKEM 导致的老客户端失效
- **v3.5.4 新增**：安装/升级内核后打印 REALITY 客户端兼容性提示，并写出 `reality-client-compat.txt`
- **v3.5.4 调整**：REALITY inbound 的 `dest` 在新内核上输出为 `target`（<24.9.30 自动回退 `dest`），`jq` 计算键构建
- **v3.5.4 修复**：`$var` 紧跟全角标点导致变量名解析错误（5 处提示文案）
- **v3.5.5 新增**：升级前兼容闸门（继续 / 换兼容版本 / 取消；非交互默认取消，`VAIO_ALLOW_CLIENT_BREAKING=1` 放行）
- **v3.5.5 新增**：升级前备份内核 + 升级后 `xray -test` 自检，失败自动回滚并重启服务
- **v3.5.5 新增**：自动生成客户端补丁（mihomo proxies 片段 / Sub-Store 脚本 / 兼容说明），菜单 2→5→4 可手动刷新
- **v3.5.5 调整**：备份与回滚跟随 `command -v xray` 的实际路径，兼容非 `/usr/local/bin` 安装

上游 v3.5.3 已包含的关键修复（一并收录）：

- 兼容 Xray 26.x 的 `xray x25519` 输出格式变更（同时匹配 `PublicKey:` 与 `Password (PublicKey):`，修复 Reality 密钥提取失败）
- 协议菜单 15 项，含「Trojan + WS」独立入口
- Cloudflare 场景（VMess-WS / VLESS-WS）分享链接与 Clash Meta / Surge / Loon 配置输出
- 流量查询改用 bash 数组传参，去掉 `eval` 拼接
- 启动时自检 Bash 版本

## 免责声明

本项目仅供学习交流与个人使用，请遵守所在地区法律法规。使用本项目产生的任何后果由使用者自行承担。
