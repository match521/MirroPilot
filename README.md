# MirroPilot · 镜航投屏台

> 把 Android 真机接上桌面，也让 AI 随时接管。

Windows 桌面级 Android 投屏、多机管理与 AI 智能体操控工作台（绿色便携版，解压即用，免装 Python）。

## 下载与安装

前往右侧 **[Releases](https://github.com/match521/MirroPilot/releases/latest)** 下载最新的 **`MirroPilot-win64-portable.zip`**，解压后双击 `MirroPilot.exe` 即可使用。

- **当前版本**：`v3.0.0`
- **安装包 SHA256**：`ff84c83fa985ca2a96711320134399936499e2deb086521b03a66c908b0fba13`
- **自动更新**：客户端已内置本仓库 Releases 更新源，后续新版本会在启动时自动检测提示，支持一键下载校验并无损热替换升级（不丢失 `%APPDATA%\ScrcpyDesk\` 中的个人配置）。

## 核心特性

- **桌面投屏与多机工作台**：USB / 无线配对连接、8 套常用预设、单列自适应贴边遥控条、多机窗口平铺、设备健康体检、`FLAG_SECURE` 防截屏黑屏自动诊断。
- **可交互截图与调试箱**：截图直接点击/滑动（含波纹与轨迹反馈）、UI 控件透视叠加层、右键复制高清截图到剪贴板、无窗口后台直录 5 秒 MP4、应用详情查看、`logcat` 实时日志抓取、ADB 控制台与自定义快捷宏。
- **AI 智能体操控（MCP + Skill + CLI）**：随包提供免 Python 启动器 `MirroPilotMCP.exe`，内置 **33 个操控工具**，支持一键接入 **10 大主流 AI 工具**（Antigravity、DeepSeek Harness、Claude Code / Desktop、Codex CLI、Cursor、Windsurf、WorkBuddy、Gemini CLI、OpenCode 及通用 `.agents`）。
- **独立引擎热升级**：内置投屏引擎支持在「设置与环境 → 检查/升级引擎」中独立在线更新，含备份与失败自动回滚保护。

## 反馈与说明

本仓库仅用于发布安装包与自动更新清单，不托管程序源代码。

- 内置/依赖第三方组件说明：
  - `scrcpy`（Apache License 2.0）— Genymobile / Romain Vimont
  - `Android Debug Bridge / ADB`（Apache License 2.0）— Android Open Source Project
  - `PyQt6 / Qt` — Riverbank Computing / Qt
