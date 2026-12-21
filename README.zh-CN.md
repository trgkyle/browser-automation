<div align="center">

<img src="assets/logo.png" alt="Browser Automation" width="96" height="96" />

# Browser Automation

**创建并管理多个浏览器配置文件，每个配置文件使用独立代理，并用 AI 编写的脚本实现自动化。免费。**

[English](README.md) · [Tiếng Việt](README.vi.md) · **简体中文**

[![最新版本](https://img.shields.io/github/v/release/trgkyle/browser-automation?label=%E4%B8%8B%E8%BD%BD&color=10b981)](https://github.com/trgkyle/browser-automation/releases/latest)
![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%2010%20%2F%2011%20x64-0078d4)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F73-10b981?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)

</div>

<p align="center"><img src="assets/screenshots/profiles.png" alt="配置文件管理" width="900" /></p>

---

## 下载

1. 打开[**最新版本**](https://github.com/trgkyle/browser-automation/releases/latest)。
2. 在 **Assets** 中下载 `Browser Automation Setup <版本号>.exe`。
3. 运行安装程序并按提示操作，安装后会自动创建桌面快捷方式。

## 截图

**代理管理**：一键检测 IP、国家、类型和延迟。

<img src="assets/screenshots/proxies.png" alt="" width="900" />

**自动化**：描述任务，AI 自动编写并测试脚本。

<img src="assets/screenshots/automation.png" alt="" width="900" />

## 功能

### 配置文件（Profile）

- 可创建任意数量的浏览器配置文件。每个配置文件拥有独立的 Cookie、登录状态、历史记录和存储，彼此完全隔离。
- 可使用 **Google Chrome**、**Microsoft Edge** 或 **Chromium** 打开。
- 每个配置文件拥有独立且固定的 Canvas 和音频指纹。
- 语言和时区自动跟随代理所在地区。
- 支持分组、搜索、复制，以及批量打开或关闭。
- **手动登录模式**：以普通方式启动浏览器，不启用自动化，登录账号时验证码最少。

### 代理

- 支持粘贴常见格式的代理列表：`host:port`、`host:port:user:pass`、`http://user:pass@host:port`、`socks5://...`。
- 支持 HTTP 和 SOCKS5，可带或不带账号密码。
- 一键检测代理：出口 IP、国家、延迟以及 IP 类型（**住宅**、**数据中心**或**移动**）。
- WebRTC 显示代理 IP，不会泄露真实 IP。
- 登录用户可使用**免费公共代理**。

### 自动化与 AI

- 编写可在任意配置文件上运行的脚本：像真人一样点击、输入、滚动、等待和读取页面。
- **AI 帮你写脚本。** 描述任务后，AI 会查看页面、编写代码、试运行并自动修复。
- AI 仅在编写脚本时消耗 token，写好后脚本自行运行。
- 可通过内置 MCP 服务器使用你熟悉的 AI 编程工具（Claude Code、Gemini CLI、Codex 等）。
- 共享的公共脚本库：可直接运行，也可复制后修改。
- 可在多个配置文件上同时运行脚本，并实时查看日志。

### 扩展程序与资源

- Chrome 扩展只需安装一次（来自 Chrome 应用商店或 `.crx` / `.zip` 文件），所有配置文件均可使用。
- 在应用中保存图片、视频等文件，供脚本使用（例如随机上传一张图片）。

### 20 种语言

- 界面支持 English, Tiếng Việt, 简体中文, 한국어, 日本語, Español, Português, Français, Deutsch, Italiano, Nederlands, Русский, Türkçe, العربية, اردو, हिन्दी, বাংলা, Bahasa Indonesia, ไทย, Filipino。
- 首次启动时自动跟随电脑语言，可随时在**设置**或侧边栏底部的语言菜单中切换。
- AI 助手会使用你选择的语言回复、命名脚本并记录运行日志。

## 安全吗？

**我们承诺：**本应用不含任何病毒、恶意软件或跟踪程序。每个版本都经过 VirusTotal 上 70 多款杀毒引擎扫描，你可以自行查看：

[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F73-10b981?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5) **[查看最新版本的 VirusTotal 报告](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)**

## 系统要求

|          |                                                                   |
| -------- | ----------------------------------------------------------------- |
| 操作系统 | Windows 10 或 11，64 位                                           |
| 浏览器   | 已安装 Google Chrome 或 Microsoft Edge。Chromium 可在应用内下载。 |
| 磁盘     | 应用约 500 MB，另需配置文件所占空间                               |

## 快速上手

1. **添加代理**：进入**代理**页面，点击**添加代理**，粘贴列表后点击**检测**。
2. **创建配置文件**：进入**配置文件**页面，点击**新建配置文件**，选择浏览器和代理。
3. **打开**：点击**打开**。浏览器启动时代理、语言和时区均已设置好。
4. **自动化**：进入**自动化**页面，点击**创建脚本**，告诉 AI 助手要做什么，然后在一个或多个配置文件上运行。

## 常见问题

<details>
<summary><b>真的免费吗？</b></summary>

是的。应用、公共代理和 AI 脚本助手均可免费使用。为保证公平，AI 请求有频率限制。
</details>

<details>
<summary><b>我的数据保存在哪里？</b></summary>

配置文件、扩展程序和文件仅保存在你的电脑上，位于 `%APPDATA%\Browser Automation`。登录后，只有脚本和代理会保存到你的账号。
</details>

<details>
<summary><b>可以使用电脑上已有的 Chrome 配置文件吗？</b></summary>

你可以将任意文件夹设为配置文件的数据目录。但 Chrome 自身的默认配置文件目录无法运行脚本，因为 Chrome 136 及以上版本禁止在该目录上使用自动化。
</details>

<details>
<summary><b>如何反馈问题或提出功能建议？</b></summary>

请提交 [issue](https://github.com/trgkyle/browser-automation/issues)，并注明应用版本（显示在左侧菜单底部）和复现步骤。
</details>

## 合理使用

请仅将本应用用于你有权进行的操作，并遵守所访问网站的条款。你需对自己的使用方式负责。
