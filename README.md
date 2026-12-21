<div align="center">

<img src="assets/logo.png" alt="Browser Automation" width="96" height="96" />

# Browser Automation

**Create and manage many browser profiles, each with its own proxy, and automate them with AI-written scripts. Free.**

**English** · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md)

[![Latest release](https://img.shields.io/github/v/release/trgkyle/browser-automation?label=Download&color=10b981)](https://github.com/trgkyle/browser-automation/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078d4)
[![Downloads](https://img.shields.io/github/downloads/trgkyle/browser-automation/total?color=6b7280)](https://github.com/trgkyle/browser-automation/releases)
<!-- virustotal-badge:start -->[![VirusTotal](https://img.shields.io/badge/VirusTotal-report-6b7280?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5)<!-- virustotal-badge:end -->

</div>

---

## Download

1. Open the [**latest release**](https://github.com/trgkyle/browser-automation/releases/latest).
2. Under **Assets**, download `Browser Automation Setup <version>.exe`.
3. Run the installer and follow the steps. A desktop shortcut is created for you.

> [!NOTE]
> If Windows SmartScreen shows "Windows protected your PC", click **More info** → **Run anyway**. The installer is not code-signed yet.

The app checks for new versions on its own and can update itself from inside the app. From time to time an older version stops working and asks you to update; updating is free and takes one click.

## Features

### Profiles
- Create as many browser profiles as you need. Each profile has its own cookies, logins, history and storage, fully separated from the others.
- Open profiles in **Google Chrome**, **Microsoft Edge** or **Chromium**.
- Each profile gets its own consistent canvas and audio fingerprint.
- Language and time zone follow the proxy's location automatically.
- Group, search, duplicate, and open or close many profiles at once.
- **Open for manual login**: runs the browser plainly, with no automation, for the fewest captchas when you sign in to accounts.

### Proxies
- Paste a list of proxies in any common format: `host:port`, `host:port:user:pass`, `http://user:pass@host:port`, `socks5://...`.
- HTTP and SOCKS5, with or without a username and password.
- One click checks each proxy: exit IP, country, latency, and IP type (**residential**, **datacenter** or **mobile**).
- WebRTC shows the proxy's IP, not your real one.
- **Free public proxies** are available to every signed-in user.

### Automation and AI
- Write scripts that run on any profile: click, type, scroll, wait and read pages like a real user.
- **The AI writes the scripts for you.** Describe the task, and the AI looks at the page, writes the code, test-runs it and fixes it.
- The AI only uses tokens while writing a script. Once written, the script runs on its own.
- Use your own AI coding tool (Claude Code, Gemini CLI, Codex...) through the built-in MCP server.
- A shared library of public scripts you can run right away or copy and edit.
- Run a script on many profiles at the same time and follow the live log.

### Extensions and resources
- Install Chrome extensions once, from the Chrome Web Store or from a `.crx` / `.zip` file, and they load in every profile.
- Keep images, videos and other files in the app, and use them in scripts (for example to upload a random image).

### 20 languages
- The app is available in English, Tiếng Việt, 简体中文, 한국어, 日本語, Español, Português, Français, Deutsch, Italiano, Nederlands, Русский, Türkçe, العربية, اردو, हिन्दी, বাংলা, Bahasa Indonesia, ไทย, Filipino.
- It follows your computer's language on first launch. Change it any time in **Settings** or from the language menu at the bottom of the side bar.
- The AI assistant replies, names scripts and writes run logs in the language you choose.

### Account (optional)
- Everything works without an account. Profiles, extensions and files always stay on your computer.
- Sign in to sync your scripts and proxies between computers and to use the free public proxies.

## Is it safe?

The app contains no viruses, malware or tracking. Every release is checked so you can see for yourself:

<!-- virustotal:start -->
**Latest installer**: [![VirusTotal](https://img.shields.io/badge/VirusTotal-report-6b7280?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5) `Browser Automation Setup 1.0.0.exe` · SHA-256 `52d51a2c8a0b9c734b542f84257392a76dfe8785c84be784924c32f5b0cb5dc5`
<!-- virustotal:end -->

- **VirusTotal report**: each [release](https://github.com/trgkyle/browser-automation/releases) lists the installer's **SHA-256** and a link to its VirusTotal scan (70+ antivirus engines).
- **Check that your file is the real one**: in PowerShell, run the command below and compare the result with the SHA-256 in the release notes. If they match, your file is exactly the one that was scanned.

  ```powershell
  Get-FileHash "$env:USERPROFILE\Downloads\Browser Automation Setup <version>.exe" -Algorithm SHA256
  ```

- **About warnings**: the installer is not code-signed yet, so Windows SmartScreen may warn about an "unrecognized app", and once in a while one or two lesser-known engines on VirusTotal may flag it out of caution. This is common for new, unsigned apps (especially ones that control browsers) and does not mean the file is infected. Look at the full VirusTotal report: well-known engines (Microsoft, Kaspersky, ESET, Bitdefender...) report it as clean.
- Download only from this repository's **Releases** page.

## Requirements

| | |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Browser | Google Chrome or Microsoft Edge installed. Chromium can be downloaded from inside the app. |
| Disk | About 500 MB for the app, plus space for your profiles |

## Quick start

1. **Add proxies**: open **Proxies**, click **Add proxy**, paste your list, then click **Check**.
2. **Create a profile**: open **Profiles**, click **New profile**, pick a browser and a proxy.
3. **Open it**: click **Open**. The browser starts with the proxy, language and time zone already set.
4. **Automate**: open **Automation**, click **Create script** and tell the AI assistant what to do. Then run it on one or more profiles.

## FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes. The app, the public proxies and the AI script assistant are free to use. Requests to the AI are rate-limited to keep the service fair.
</details>

<details>
<summary><b>Where is my data stored?</b></summary>

Profiles, extensions and files are stored on your computer only, in `%APPDATA%\Browser Automation`. When you sign in, only your scripts and proxies are saved to your account.
</details>

<details>
<summary><b>Can I use my existing Chrome profile?</b></summary>

You can point a profile at any folder you choose. Chrome's own default profile folder can't be automated, because Chrome 136 and later block automation on it.
</details>

<details>
<summary><b>How do I report a bug or ask for a feature?</b></summary>

Open an [issue](https://github.com/trgkyle/browser-automation/issues). Please include the app version (shown at the bottom of the side menu) and the steps to reproduce.
</details>

## Responsible use

Use this app only for tasks you are allowed to do, and follow the terms of the websites you visit. You are responsible for how you use it.
