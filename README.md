# AGY Lab

[English](README.md) | [简体中文](README_zh.md)

A local experimental build of Antigravity for macOS Apple Silicon, Windows x64, and Linux x64. It allows using third-party models in the native model selector and Orchestrator, storing multiple Google and ChatGPT accounts, and manually switching the active account; Windows builds can optionally support WSL workspaces (experimental). Lab uses an independent application identifier (`com.local.agy-lab`), dedicated data directories, separate credential storage, and an `agy-lab://` OAuth callback scheme, without overwriting original configurations or sessions.

> **Unofficial project.** AGY Lab is not affiliated with Google, Antigravity, or OpenAI. This repository provides only project source code and local build scripts; it does not distribute Antigravity binaries, `app.asar`, icons, Electron archives, or pre-built applications. Please generate your local build using your own lawfully obtained Antigravity installation package. Before modifying the client or using experimental subscription sign-in, please independently verify applicable licenses, terms of service, and account eligibility.

## Connecting Third-Party Models

1. Open AGY Lab, sign in to the main window with your Google account as usual, and open **AGY Lab → 账号与模型连接…** (Accounts & Model Connections). On Windows and Linux, these entry points are located in the system tray menu; if there is no system tray (such as on default GNOME), right-click **Antigravity Lab → 账号与模型连接…** in your application launcher.
2. Choose a connection method:
   - **API Key**: Enter the base URL and API key of an OpenAI-compatible service, then click **获取模型** (Fetch Models). Endpoints must use HTTPS; unencrypted HTTP is only accepted for localhost and private network addresses (`10.x`, `172.16–31.x`, `192.168.x`, `169.254.x`, IPv6 `fc00::/7` and `fe80::/10`, dotless hostnames, and `.local`, `.internal`, `.home.arpa` domains), in which case the API key and conversation are transmitted in plaintext over the local network. Existing connections can reuse saved credentials from the list. A provider's catalog may include models that do not support chat; you can click **测试工具** (Test Tools) to verify tool-calling compatibility.
   - **ChatGPT Subscription (Experimental)**: Click **Sign in with ChatGPT**, complete the authorization in your browser and allow subscription sharing, then click **获取订阅模型** (Fetch Subscription Models). Availability depends on account eligibility, authorization, and server-side support; this connection uses your subscription sharing quota and will not automatically fall back to API billing once limits are reached.
3. Select the desired models, click **添加所选模型** (Add Selected Models), and restart Lab. Adding or removing connections requires a restart to update the model catalog. Models and reasoning levels will appear in the native model selector as well as the role lists under **Settings → Models → Orchestrator Settings**.

Reasoning levels are determined in the following priority order: reasoning levels manually checked under **推理** (Reasoning) in "Saved Models" → levels reported by the service in the model catalog → built-in levels recognized by model name patterns (GPT / o-series, GLM 5.2+, DeepSeek V4, Kimi K3, Qwen4-Max / Qwen3.8, Doubao Seed 2.1, MiniMax M3.1 Flash, Grok 4.5+, Gemini 2.5+). When a reasoning level is selected, Lab includes `reasoning_effort` in the request; unchecking all levels provides only the bare model without this parameter, suitable for services that reject it. Restart Lab after changes to take effect; click **恢复自动识别** (Restore Auto-Detection) to revert manual selections.

Third-party models can be used interchangeably with official models within the same session, or assigned as planners or workers in Orchestrator. Reading/writing files, executing commands, and tool approvals remain handled by Antigravity.

### Request Routing & Diagnostics

- Only generation requests targeting selected third-party models are routed to the corresponding provider. Lab rebuilds requests without copying Google headers or project metadata, but **sends the conversation context, code snippets, and tool results required for generation to the chosen provider**. Google authentication, quota tracking, and official model requests continue to go directly to Google; Lab only appends local connections into the returned model catalog.
- Third-party tool calls are recorded into the session with placeholder signatures, and provider reasoning state is maintained locally by Lab for subsequent requests to the same service. For official OpenAI API key requests, Lab keeps cacheable prefixes for tool definitions and system instructions stable where applicable, expressing prompt modifications through incremental messages. Cache hits are not guaranteed.
- If an external request fails due to network errors before receiving an HTTP response (such as connection reset or DNS resolution failure), it is retried up to 3 times (with 1s, 2s, 4s backoff); deterministic errors such as rejected redirects are not retried; non-2xx status codes, failures after the response stream has begun, or user cancellations are not retried. Any final error displays the model, provider, and available failure reason (such as network error codes), without automatically falling back to another model.
- Click **显示云端请求清单** (Show Cloud Request Log) to inspect paths, status codes, and request structure metrics; the log does not record request headers, tokens, conversation bodies, or file contents. Click **导出模型诊断** (Export Model Diagnostics) to view the model list supplied by the language server to the UI. Review model names, tool names, and other environment details before sharing diagnostic files.

API keys, ChatGPT OAuth credentials, and saved Google account copies are stored in the Lab user data directory using Electron `safeStorage`; macOS uses Keychain, Windows uses DPAPI, and Linux protection depends on the keyring chosen by Electron. If Linux falls back to `basic_text`, credentials can still be saved, but local protection is weak, and the **账号与模型连接…** (Accounts & Model Connections) window will display a clear warning. See [SECURITY.md](SECURITY.md) for further security boundary details and vulnerability reporting guidelines.

## Multi-Account Management

Both Google and ChatGPT support keeping multiple accounts signed in, with only one active "current" account in use at any given time, switched manually. All controls are accessible in the **账号与模型连接…** (Accounts & Model Connections) window.

### Google Accounts

- **Remember Account**: After signing in from the main window, the account appears under "Google Accounts" (Google 账号) and is marked as current.
- **Add**: Click **添加 Google 账号** (Add Google Account); the main window switches to a signed-out state (with the previous account preserved), allowing you to sign in with another account.
- **Switch**: Click **切换** (Switch) next to the target account; the language server restarts, and reloading the main window activates the selected account. Local conversation history is shared across all accounts.
- **Remove**: Click **移除** (Remove) to forget the account locally without revoking Google authorization.

> [!WARNING]
> Do not use the native Sign Out button in the main window when switching accounts: doing so revokes the credentials on Google's servers, preventing you from switching back later.

Active account credentials remain managed by the language server; Lab only updates its own login entries when switching accounts. macOS uses Keychain and Windows uses Credential Manager. On Linux, multi-account switching requires a Secret Service providing the `login` collection, along with system Python 3 `libsecret` bindings (e.g., `python3-gi`, `gir1.2-secret-1` on Debian/Ubuntu). Without a Secret Service, the language server falls back to Lab's isolated local file storage, allowing a single account to sign in but disabling multi-account switching. Copies of other accounts are stored via Lab's `safeStorage`. Validated with real accounts on macOS; account switching on Windows local workspaces and Linux desktop is not yet validated. WSL workspace sign-in is stored inside the distribution and does not support switching.

### ChatGPT Accounts

- **Add**: Click **添加 ChatGPT 账号** (Add ChatGPT Account) and authorize in your browser. Authorization applies to whichever ChatGPT account is currently logged into the browser; switch accounts in your browser prior to adding another. An account cannot be added multiple times.
- **Switch**: Click **切换** (Switch) next to the target account; subsequent requests immediately use that account's subscription sharing quota without requiring a restart. Adding an account does not switch to it automatically; only the first added account becomes active by default.
- **Remove**: Signs out the account and attempts to revoke authorization; if the active account is removed, Lab automatically switches to the next one in the list.

Added subscription models are shared across all ChatGPT accounts. When accounts have different subscription tiers, a model may not be available on another account; re-run **获取订阅模型** (Fetch Subscription Models) under that account to refresh. The initial request following a switch will miss the prompt cache.

## Local Build

Requires Python 3.11+, Node.js 22.12+, and `@electron/asar`. macOS builds also require Xcode Command Line Tools.

1. Run `npm install` in the repository root to install build dependencies; Alternatively, a globally installed `asar` binary on your `PATH` can be used.
2. Download the platform-specific Electron zip and `SHASUMS256.txt` from the [official Electron 44.9.1 release page](https://github.com/electron/electron/releases/tag/v44.9.1), place them in `build/source/`, and rename the checksum file to `electron-44.9.1-SHASUMS256.txt`.
3. Run the command for your target platform below. Existing outputs will not be overwritten; when side-by-side builds are needed, specify an alternate output path under `dist/` with `--output`.

### macOS Apple Silicon

Requires Antigravity **2.35.1, 2.35.2, or 2.36.0** with a valid Google code signature at `/Applications/Antigravity.app`:

```sh
python3 scripts/build_app.py --source /Applications/Antigravity.app
```

Output is placed at `dist/Antigravity Lab.app`. The build script validates the original application signature and Electron archive, and signs the launcher and language server in the copy with local ad-hoc signatures.

### Windows x64

Requires the installation directory of official Windows x64 Antigravity **2.35.1, 2.35.2, or 2.36.0**. Output is a portable directory at `dist\Antigravity Lab\`. Version 2.36.0 has verified build output and unauthenticated startup on Windows; authenticated operation (including Google account switching) is not yet verified on Windows:

```powershell
python scripts\build_app.py --source "$env:LOCALAPPDATA\Programs\antigravity"
```

Windows builds do not depend on the Authenticode status of installed binaries: while `Antigravity.exe` and `language_server.exe` in supported versions are `NotSigned` post-installation, the official NSIS installer package itself carries a valid Google LLC Authenticode signature. The build verifies `resources\app.asar` and `resources\bin\language_server.exe` under `--source`, as well as a deterministic tree hash of relative paths and contents in `resources\app.asar.unpacked`, against pre-registered version hashes; it also validates version and patch anchor signatures inside the ASAR. If any unregistered `.exe`, `.cmd`, `.bat`, `.ps1`, or `.js` file is detected under `resources\bin\`, the build halts. The Electron ZIP is validated against the bundled official SHA-256 manifest, and the internal Electron version is checked.

`--installer` provides optional supplemental origin verification. Only when explicitly supplied, the script requires the NSIS installer to possess a valid Google LLC Authenticode signature and match the verified product version of the installation directory. The script does not search for installers automatically:

```powershell
python scripts\build_app.py --source C:\path\to\antigravity --installer C:\path\to\Antigravity-x64.exe
```

If the language server copy has no PE certificate table, certificate stripping is skipped; if a trailing certificate block invalidated by patching is present, the build strips it from the copy and zeroes the PE checksum. The Windows build features isolated data directories, Windows Credential isolation, `agy-lab://` protocol callback, system tray entries, and the `com.local.agy-lab` AppUserModelID.

Windows builds use only Python and `asar`, so the same command (without `--installer`) can also be run on macOS against an original Windows installation directory; input hash calculations are identical across platforms.

#### WSL Workspace (Experimental)

Currently supports 2.36.0 only. WSL-enabled builds have been verified on Windows + Ubuntu to install the bundled Linux language server into the distribution and start it; authentication and third-party model handoff are not yet verified.

WSL workspaces require bundling the matching official Linux x64 language server during build; the 2.36.0 binary is published at <https://storage.googleapis.com/antigravity-public/antigravity-hub/2.36.0-5596661662220288/unsigned/language_server-linux-x64>. The build verifies its registered SHA-256, applies patches, and bundles it with Lab:

```powershell
python scripts\build_app.py --source "$env:LOCALAPPDATA\Programs\antigravity" --wsl-server C:\path\to\language_server-linux-x64
```

The language server inside WSL must also be able to reach the Lab model proxy running on Windows: add `networkingMode=mirrored` under `[wsl2]` in `%UserProfile%\.wslconfig` (Windows 11 22H2+), run `wsl --shutdown`, and reopen Lab. Lab tests the proxy connection from inside the distribution when launching a WSL session (requires `bash` in the distro); if unreachable, the WSL session can still operate using official Google models, and Lab will notify that third-party models are unavailable. Builds without `--wsl-server` cannot connect to WSL. Lab uses isolated `~/.agy-lab-server` and `~/.agy-lab` directories inside the distro; as on Windows, global rules and Skills symlink to the distro's `~/.gemini` copy from the original app. Remote SSH workspaces remain unsupported.

### Linux x64

**Experimental**: Can be built and launched in an unauthenticated state; post-login features have not been verified on a real Linux desktop (see details below). Supports official Linux x64 Antigravity **2.36.0** only (ARM64 unsupported); does not require installing or running the original application. Download [Antigravity.tar.gz](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.36.0-5596661662220288/linux-x64/Antigravity.tar.gz), the official `electron-v44.9.1-linux-x64.zip`, and its checksum manifest into `build/source/`, renaming the manifest as described above. Extract and run from repository root:

```sh
tar -xzf build/source/Antigravity.tar.gz -C build/source
python3 scripts/build_app.py --source build/source/Antigravity-x64
"dist/Antigravity Lab/Antigravity Lab"
```

The output is a portable directory at `dist/Antigravity Lab/`. You may pass `--zh /path/to/antigravity-zh` to build with a Chinese UI. The build verifies the original ASAR, unpacked resource tree, language server, and Electron ZIP; it does not retain host or update configurations from the original app. No deb, rpm, or AppImage packages are generated.

Linux builds also rely solely on Python and `asar`, so you can build on macOS and copy the entire output directory to Linux to run (executable permissions in the archive are preserved). On macOS, invoke the Linux build script directly and specify `--output` to avoid the macOS default path:

```sh
python3 scripts/platform_linux.py --source build/source/Antigravity-x64 --output "dist/linux/Antigravity Lab"
```

**Chromium Sandbox on Ubuntu 24.04 and Similar Systems**: If startup fails with `No usable sandbox` or `Operation not permitted` during user namespace creation, check kernel logs for AppArmor denials and verify `sysctl kernel.apparmor_restrict_unprivileged_userns`. AppArmor may restrict Electron under new paths from creating user namespaces required for sandboxing; the build retains standard execution permissions for `chrome-sandbox` from the official ZIP, but does not escalate permissions or configure root SUID. Do not bypass this with `--no-sandbox` or by globally disabling restrictions. Administrators can consult [Chromium documentation](https://chromium.googlesource.com/chromium/src/+/main/docs/security/apparmor-userns-restrictions.md) to add an AppArmor profile with `userns,` strictly for the trusted, non-user-writable absolute path of the Lab binary. Alternatively, in an installation directory managed entirely by root and non-writable by unprivileged users, an administrator may verify `chrome-sandbox` against the validated Electron ZIP and configure it as `root:root` with mode `4755`; never set SUID inside a writable portable directory.

First launch creates a desktop entry at `~/.local/share/applications/com.local.agy-lab.desktop` (or `$XDG_DATA_HOME/applications/`) and registers `agy-lab://` via `xdg-mime`. The browser forwards callback URLs as command-line arguments to Lab, handled by Electron's single-instance lock in running instances; original launchers and `antigravity://` remain untouched. If the output directory is moved, run the executable once from the new location to update the desktop launcher. The launcher currently lacks a dedicated icon and displays a generic icon in application menus.

To uninstall, remove the output directory and `com.local.agy-lab.desktop` (Lab does not clean this up automatically); to remove all data as well, delete the data directories described below.

Lab and language server data default to `~/.config/AGY Lab/` (or `$XDG_CONFIG_HOME/AGY Lab/`). As on other platforms, only global rules and Skills can be linked and shared; sessions and configurations remain completely isolated.

Main window launch, language server startup, Lab data isolation, `agy-lab://` registration, and launching the connections window from the desktop shortcut have been verified in an Xvfb session on Linux x64 with isolated user environments. When the system keyring is not in use, the connections window shows a weak protection warning. Real account login and callbacks, third-party model handoff, and Google multi-account switching remain **unverified**.

### Optional: Chinese UI Localization

Chinese UI support is provided by the [antigravity-zh](https://github.com/Fanch-hui/antigravity-zh) project (MIT License) by the same author. This repository contains only integration logic and does not include its source code or translation dictionaries; point the build script to a checked-out copy. The build executes code from that directory, so verify the source integrity if using an external copy:

```sh
git clone https://github.com/Fanch-hui/antigravity-zh.git /path/to/antigravity-zh
python3 scripts/build_app.py --source /Applications/Antigravity.app --zh /path/to/antigravity-zh
```

The build executes the localization project's UI compatibility checks first and halts if checks fail; when a new Antigravity version is released, compatibility updates in antigravity-zh are required before building with Chinese localization. The translation script runs only after the main UI document is ready, does not open debug ports, and does not affect internal browser tabs.

### Optional: Context & Usage Panel

[agy-context-speed](https://github.com/Fanch-hui/agy-context-speed) is an Antigravity side-panel extension by the same author that displays context consumption, generation speeds, cache hits, and usage statistics. Its default installer targets the original application; because Lab uses an independent data directory, this repository provides a patch `plugins/agy-context-speed.lab.patch` that scopes the plugin to Lab's own sessions and adds statistics for third-party models (current session, weekly, and monthly token usage with equivalent API cost estimations, not subscription billing). The patch corresponds to upstream commit `58ea9dd`:

```sh
git clone https://github.com/Fanch-hui/agy-context-speed.git
cd agy-context-speed
git apply -p1 /path/to/agy-lab/plugins/agy-context-speed.lab.patch
```

Then, with Lab completely closed, manually install it into Lab's data directory (`~/Library/Application Support/AGY Lab/gemini/config` on macOS, `%APPDATA%\AGY Lab\gemini\config` on Windows, and `~/.config/AGY Lab/gemini/config` by default on Linux):

1. Copy `plugin.json`, `sidecars/`, and `README.md` to `plugins/agy-context-speed/` within that directory.
2. In `config.json` inside that directory, add `"sidecars": { "agy-context-speed/monitor": { "enabled": true } }` (append this entry if `sidecars` already exists).

Do not run the extension's original installation script on the patched copy, as it will install into the original app's `~/.gemini`. After relaunching Lab, open the panel via **⋮ → Extensions → Context & Speed** in the upper-right corner of the conversation. WSL session data resides inside the distribution and is not accessible to the panel.

### Verification & FAQ

- `npm test` runs automated test suites without requiring Antigravity installation packages or real accounts. Local HTTP test servers require access to `127.0.0.1`. Real sign-in, UI workflows, and Orchestrator delegation require manual validation.
- `python -m unittest discover -s test -v` runs Python unit tests, covering PE / ELF patching and build input validation without needing real installers or PowerShell.
- **Build fails after updating original app**: This project checks against specific supported versions, input hashes, and patch anchors; new upstream releases are not guaranteed to work automatically. Please use supported versions or wait for corresponding updates; do not bypass validation checks.
- **macOS reports application cannot be verified**: Lab is a locally built, ad-hoc signed copy, not a distribution signed by Google or notarized by Apple. Confirm that source files and build procedures are trusted, then follow standard macOS security dialog prompts; do not disable system-wide Gatekeeper checks.

## License

Original source code in this project is licensed under the [MIT License](LICENSE). Third-party components including Antigravity, Electron, antigravity-zh, and agy-context-speed retain their respective licenses and terms.
