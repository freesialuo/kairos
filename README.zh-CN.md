# Kairos

[English](README.md) · **简体中文**

[![License: AGPL-3.0-only](https://img.shields.io/badge/license-AGPL--3.0--only-blue)](LICENSE)

Kairos 是运行在 Cloudflare Workers 上的单用户日历与提醒应用。它导入 ICS 订阅，通过经鉴权的 HTTP API 接收事件，并通过 Bark 发送提醒。浏览器端和 Worker 共用同一套 Rust 类型。一个以 SQLite 为存储的 Durable Object 负责日历、会话和提醒队列。

## 亮点

- **自己运行。** Durable Object 的闹钟会在事件开始前唤醒应用，即使没有人打开网站。空闲时不运行任何代码，只有每六小时一次的看门狗。
- **全程 Rust。** Worker、Durable Object、Leptos 浏览器端、测试和构建工具全部是 Rust。请求和响应类型是共用的，一端改了字段，另一端就无法编译。
- **不依赖认证服务的通行密钥。** WebAuthn 校验在应用内实现，另有带限速的恢复码，用于首次设置和设备丢失。
- **脱离平台也能测试。** 所有行为都在核心 crate 里，只通过数据库、时钟、随机源、HTTP 和闹钟这几个端口接触平台，大部分逻辑用普通的 `cargo test` 就能运行。
- **占用很小。** 设计目标是在正常的单用户负载下不超出 Workers 免费套餐。

## 部署到 Cloudflare

[把 GitHub 连接到 Cloudflare Workers Builds](docs/deployment.md#deploy-automatically-from-github)，每次推送到 `main` 时自动部署；或者[用 Wrangler 从本地检出部署](docs/deployment.md#1-get-the-repository-and-build-tools)。两种方式都包含域名设置、运行时密钥、通行密钥注册，以及向你的 Bark 设备发送一条测试提醒。部署文档为英文。

## 本地构建与测试

安装部署指南中列出的工具后，在仓库根目录运行以下命令。

| 命令 | 检查内容 |
| --- | --- |
| `cargo xtask build` | 构建浏览器端和 Worker 的发布包，并在本地运行一次 Wrangler 部署演练。 |
| `cargo xtask test` | 运行 workspace 的原生测试、Node 下的核心 WebAssembly 测试，以及 Clippy。 |
| `cargo xtask e2e` | 在 8799 端口启动本地 Wrangler，用带虚拟通行密钥的 Chrome 检查初始设置、登录，以及向本地 Bark 替身的投递。 |

`e2e` 需要 Chrome 或 Chromium。浏览器不在常见位置时，请设置 `KAIROS_CHROME_PATH`。

## 使用与运维

- **Settings** 管理显示时区、默认提前提醒时间、全天事件的提醒时刻、Bark 地址和设备密钥、通行密钥、API 令牌和导出。用通道测试来检查真实的 Bark 设备。新建的 API 令牌只显示一次。
- **Sources** 接受 HTTPS 的 ICS 订阅。每个来源有自己的刷新间隔，以及独立的可见性和通知设置。**Events** 用来创建一次性和重复的手动事件。**Calendar** 把导入的、手动的和 API 事件一起显示。
- API 客户端发送 `Authorization: Bearer <token>`。用 `PUT /api/v1/events/{external_id}` 创建或替换一个 API 事件，对同一路径用 `DELETE` 删除，用 `GET /api/v1/events?from=…&to=…` 列出时间范围内的事件实例。带具体时刻的时间戳请写明时区偏移。请求体、限制和归属规则见架构文档。
- **Log** 显示投递尝试、来源失败、重复规则警告和后台调度错误。每六小时一次的看门狗会重新设置丢失的闹钟。平台日志用 `npx --yes wrangler@4.164.0 tail --format json` 查看。选择 Workers 套餐前，请先测量同步你最大的订阅时的 CPU 用量。
- 更换域名后，先更新两个生产环境变量并重新部署，再在新域名上走恢复流程注册新的通行密钥。浏览器通行密钥绑定在依赖方域名上。

[架构](docs/2026-11-18-rust-architecture.md) · [实现与验证状态](docs/superpowers/plans/2026-11-18-reminder-hub-rust.md) · [Worker 测量数据](docs/rust-on-workers-notes.md)

## 许可证

[AGPL-3.0-only](LICENSE)。如果你以网络服务的方式运行修改后的版本，许可证要求你向该服务的用户提供对应源代码。
