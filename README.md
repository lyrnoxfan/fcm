<div align="center">

# FocusGuard

**面向 Android 的屏幕使用时间与专注管理平台**

![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-minSdk%2026-3DDC84?logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?logo=jetpackcompose&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![Cloudflare D1](https://img.shields.io/badge/Cloudflare-D1-F38020?logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)

</div>

## 简介

FocusGuard 是一套屏幕使用时间与专注管理系统，用于统计 Android 设备上各应用的前台使用时长，并按自定义策略进行限制与提醒。它由 **Android 客户端**（Kotlin + Jetpack Compose 应用）、**云端 REST API**（Cloudflare Workers + D1）、**Web 管理控制台**（Astro + React）三部分组成，另提供可选的**自托管服务**版本。客户端本地负责用量采集与策略执行，后端负责账号、设备、策略、命令与用量的持久化，控制台通过 `/api/v1` 进行统一管理。

## ✨ 功能特性

- **前台使用统计**：基于 Android `UsageStatsManager` 采集前台应用使用时长，落库为去重的本地事件账本；`UsageAggregation` 按本地时区切日、合并重叠区间，统计按天/周/月的整机与单应用用量。
- **本地策略引擎**：纯 Kotlin 的确定性 `PolicyEngine`，支持按 App 或整机设置日/周/月用量上限、按星期与时间段的日程规则、白名单、受保护系统包、强制停止状态以及临时延时（extension）。
- **限制执行**：可选启用 `AccessibilityService`，命中策略时展示可见的限制页面（`BlockedActivity`）。
- **离线优先同步**：断网时策略在本地继续生效；`WorkManager` 每 15 分钟周期同步并支持按需触发，前台可开启同步服务。
- **自动设备注册**：首次启动生成设备 ID 与令牌，令牌存于 Android Keystore 并自动向后端注册；多账号时用 `PRIMARY_USER_ID` 指定归属。
- **云端 REST API**：账号注册/登录（PBKDF2-SHA-256 加盐哈希，仅存令牌哈希）、设备注册与心跳、版本化策略同步、用量上传，以及命令下发（`sync` / `lock` / `unlock`，带幂等键与 `pending`/`delivered`/`executed`/`failed`/`expired` 状态和过期时间）。
- **Web 管理控制台**：登录注册、设备列表与解绑、策略管理与分配、命令队列与执行状态、用量查询。
- **自托管部署**：`server/` 提供与 Worker 同源的 Node 24 + `node:sqlite` 版本，零 npm 依赖，配合 nginx 运行。
- **CI/CD**：GitHub Actions 覆盖后端、网页、核心逻辑与 Android 构建；Release 工作流签名并上传 APK 到 GitHub Release。

## 🧱 技术栈 / 架构

| 模块 | 技术栈 |
| --- | --- |
| Android 客户端 | Kotlin 2.0.21、Jetpack Compose (Material3)、Room、DataStore、WorkManager、Retrofit/Moshi/OkHttp、`UsageStatsManager`、`AccessibilityService`（minSdk 26 / targetSdk 35） |
| 核心逻辑 | 纯 Kotlin JVM 模块（`UsageAggregation`、`PolicyEngine`），JUnit 单元测试 |
| 后端 API | TypeScript、Cloudflare Workers、D1（SQLite）、Wrangler、Vitest |
| Web 控制台 | Astro 7、React 19、TypeScript、Tailwind CSS v4 |
| 自托管服务 | Node.js 24、`node:sqlite`、Nginx |

架构上采用「本地采集 + 本地执行 + 云端同步」：设备端离线也能按策略限制，联网后与服务端同步策略、上传用量并拉取命令。

## 🚀 快速开始 / 构建

**Android 客户端**（需 Android SDK，配置 `ANDROID_HOME` 或 `android/local.properties`）：

```bash
./gradlew :android:app:assembleDebug
# 生产签名（可选环境变量：KEYSTORE_PATH / KEYSTORE_PASSWORD / KEY_ALIAS / KEY_PASSWORD）
./gradlew :android:app:assembleRelease
```

**核心逻辑测试**：

```bash
./gradlew :core-tests:test
```

**后端（Cloudflare Workers + D1）**：

```bash
cd backend
npm install
npx wrangler d1 create focusguard     # 将返回的 database_id 填入 wrangler.toml
npm run db:migrate:local
npm run dev
# 生产：npm run db:migrate:remote && npm run deploy
```

**Web 控制台**：

```bash
cd web
npm install
npm run dev        # 默认 http://localhost:4321
npm run build
```

**自托管（可选，Node 24 + node:sqlite）**：

```bash
cd server
npm start          # node server.mjs，详见 server/README.md
```

> 部署要点：Android 默认 API 地址为 `http://113.44.6.95:8081`，明文流量仅对该 IP 放行；Cloudflare 生产部署需真实 D1 `database_id`、DNS/HTTPS 与生产密钥；FCM 为可选组件，REST 轮询是可靠回退。请勿提交凭据、FCM 服务密钥或本地环境文件。

## 📂 目录结构

```text
.
├── android/        # Kotlin + Compose Android 客户端
├── core-tests/     # 纯逻辑 JVM 单元测试
├── backend/        # Cloudflare Workers + D1 后端 API
├── web/            # Astro + React 管理控制台
├── server/         # 可选：Node 24 + node:sqlite 自托管服务
├── ci/             # Android 冒烟/升级辅助脚本
├── .github/        # GitHub Actions CI / Release
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew
```

## 📄 许可 / 声明

- 仓库当前未包含 `LICENSE` 文件，使用或分发前请与作者确认授权。
- **能力边界**：普通模式并非不可绕过的系统锁，也不隐藏或自动开启权限；全局锁定仅尽力拦截普通应用，系统锁屏、紧急呼叫、系统设置与权限撤销入口不受限制。无障碍权限不等同 Device Owner，不保证在所有 Android 版本、分屏或厂商系统上不可绕过。
- **安全提示**：设备注册为未认证接口，且 HTTP 传输会暴露令牌并允许篡改；请使用可信 VPN 或防火墙限制 API 访问。
- **交付边界**：仓库包含完整源码与 CI 构建定义；APK 编译与真机无障碍/使用统计验证需 Android SDK 及实体或模拟设备。
- **致谢**：本项目基于 Kotlin、Jetpack Compose、Cloudflare Workers/D1、Astro、React、Tailwind CSS 等开源项目构建。
