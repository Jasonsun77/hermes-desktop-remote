# Hermes Remote Desktop Shell / Hermes 纯远程桌面壳

A lightweight **remote-only desktop shell** for [Hermes Agent](https://hermes-agent.nousresearch.com) — connect to a remote Hermes backend **without installing Hermes locally**. Forked from the official Hermes desktop app: the local-install flow is removed and the remote connection form is the default first-run entry.

一个轻量的 **Hermes 纯远程桌面壳**——无需在本地安装 Hermes，直接连接远程后端。基于官方 Hermes 桌面端 fork：去掉了本地安装流程，首次启动默认进入远程连接表单。

- 🖥️ No local Hermes install required / 无需本地安装 Hermes
- 🌐 Connect to any remote backend / 连接任意远程后端
- 🇨🇳 UI defaults to Simplified Chinese / 界面默认简体中文

## Download / 下载

Get the latest build from the **[Releases](https://github.com/Jasonsun77/hermes-desktop-remote/releases)** page:

| File / 文件 | Description / 说明 |
|---|---|
| `Hermes-<ver>-portable.zip` | Portable, unzip and run — no installation / 免安装版，解压即用 |
| `Hermes-<ver>-win-x64.exe` | Installer (NSIS), custom install directory supported / 安装版，可自定义目录 |
| `Hermes-<ver>-win-x64.msi` | MSI installer / MSI 安装版 |

## Usage / 使用

1. Launch — the first run enters the **remote connection form** directly (no local-install step) / 启动后首次进入远程连接表单（无本地安装步骤）
2. Enter the backend URL, e.g. `192.168.5.101:9119` / 填后端地址
3. Sign in with the backend's basic-auth username & password / 用后端账号密码登录
4. Done — the Hermes desktop UI loads / 连上即用

> The UI defaults to Simplified Chinese. You can switch languages in **Settings → Appearance → Language**. / 界面默认简体中文，可在 设置 → 外观 → 语言 切换。

## Build from source / 从源码构建

Requires **Node.js >= 22.22.0**. From the `apps/desktop` directory:

```bash
npm run install:root        # root dependencies
npm run install:desktop     # desktop dependencies
npm run build               # vite + electron main + native deps
npm run builder -- --win    # produces NSIS exe + MSI + win-unpacked
```

Outputs go to `release/` (`win-unpacked/`, `Hermes-<ver>-win-x64.exe`, `Hermes-<ver>-win-x64.msi`). Note: `get-windows` native binding can only be downloaded on a **Windows host**, so packaging must run on Windows.

产物在 `release/` 目录。注意：`get-windows` 的 win32 绑定只能在 **Windows 主机**下载，打包必须在 Windows 上进行。

## Contributing / 贡献

This is an **open public repository** — you are welcome to fork it, open issues, and submit pull requests. / 公开仓库，欢迎 fork、提 issue、提 PR。

- 🐛 Found a bug? Open an [issue](https://github.com/Jasonsun77/hermes-desktop-remote/issues) / 发现问题请提 issue
- 💡 Have an idea? Submit a PR / 有想法欢迎提 PR
- The core changes live in `apps/desktop` (see the [Fork changes](#fork-changes) section) / 核心改动在 `apps/desktop`

### Fork changes / 本 fork 的主要改动

- `apps/desktop/src/components/desktop-install-overlay.tsx` — removed the local-install button, renders the remote form directly / 去掉本地安装按钮，直接进远程表单
- `apps/desktop/src/components/first-run-remote-form.tsx` — back button optional on first run / 首次运行隐藏返回按钮
- `apps/desktop/src/i18n/languages.ts` — `DEFAULT_LOCALE = 'zh'` (default Chinese) / 默认中文

## Disclaimer / 说明

Designed for private / intranet backends. The example backend address and credentials above are for the author's environment — fill in **your own** backend URL and account. / 本壳为内网/私有后端使用产物，示例地址与账号请替换为你自己的环境。

## License / 许可证

MIT (see [LICENSE](LICENSE)).
