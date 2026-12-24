# ud — UltraDesk CLI

The official UltraDesk CLI, with a built-in local MCP server for Claude and Codex

List your PCs, open the remote-control viewer, and capture a remote screen from your terminal or through Claude Desktop, Claude Code, or Codex.

`ud` follows your system language: Korean when it is Korean, English otherwise. This covers terminal output and the text the built-in MCP server gives to AI apps. Set the environment variable `UD_LANG` to choose the language: `ko` gives Korean, and any other language value (such as `en` or `ja`) gives English. [한국어 안내](#한국어)

## Requirements

- An UltraDesk account. If you need one, run `ud login` and select **Continue with Google** in the browser.
- UltraDesk installed and signed in with the same account on the PC you want to reach.
- UltraDesk installed on the PC you use to open the remote-control viewer. If the local app is missing, `ud` opens the installation page before a remote-control session starts. You can list PCs and take screenshots without the local app. [Get UltraDesk](https://ultradeskai.com)
- macOS (Apple silicon or Intel) or Windows (x64). Linux is not supported.
- [Node.js](https://nodejs.org) 22 or later for the CLI. Check your version with `node --version`. The Claude Desktop extension includes its own runtime.
- For screenshots, **Allow AI screenshots** turned on for the target PC.

## Install

```sh
npm install -g @ultradeskai/ud
ud login
```

If PowerShell says running scripts is disabled, add `.cmd`: `npm.cmd install -g @ultradeskai/ud`, then `ud.cmd login`. Or use Command Prompt.

On macOS, if npm reports a permission error, use a Node version manager or configure npm to use a global prefix that you own. If the shell cannot find `ud`, use `npm config get prefix` to find that prefix and add its `bin` directory to your shell's `PATH`. Open a new terminal and check `ud --version` after installation.

For Claude Code or Codex, register the MCP server and restart the app. Use both flags if you use both apps. The ChatGPT desktop app uses `ud mcp install --codex` too.
For Claude Code, run the command in a terminal where `claude` works; otherwise it registers only for the current folder.
If you used a 0.2.x Claude Code plugin that registered the server automatically, update it to the latest plugin or disable it before running the Claude Code registration command.

```sh
ud mcp install --claude-code
ud mcp install --codex
ud mcp install --claude-code --codex
```

Then ask your assistant to list your PCs, connect to PC 1, or show you its screen. If your login expires, the assistant can guide you through signing in again.

For Claude Desktop, select **CLI for Desktop** at [ultradeskai.com/download](https://ultradeskai.com/download) and open the downloaded `ud-<version>-node.mcpb`. If the installer does not open, select the file under **Settings → Extensions → Advanced settings → Install extension** or drop it onto the Extensions page. Select **Install**, then confirm the installation in the next dialog, and say "Sign in to UltraDesk" in the chat.

If you cannot install from the npm registry, download the npm package file (`.tgz`) from the **Terminal** tile at [ultradeskai.com/support/download](https://ultradeskai.com/support/download) and run `npm install -g ./ultradeskai-ud-<version>.tgz` in the folder where you saved it.

To try the CLI without a global installation, run `npx -y @ultradeskai/ud <command>`. Run it outside a downloaded repository because npx first looks at the current project's `node_modules` and `.npmrc`.

### Sign in

1. Run `ud login`. The terminal displays a sign-in address and opens it in the browser on this PC. If the browser does not open, copy the address and open it there.
2. Finish signing in, including two-factor authentication if enabled. Check the account shown in the browser, then approve. You have five minutes, and there is no code to copy.
3. The result returns to the terminal by itself. The browser shows that your approval was sent, and you can close that window. The CLI displays the account that was signed in, where it stored your login and what you can do next. If you approved with a different account, switch to the account you want in the browser and run `ud login` again. If the server supplies a display code, use it to identify this login under **Sign-in sessions** in UltraDesk web settings.

Run `ud login --no-browser` if you prefer to open the displayed address yourself. Open it in a browser on the same PC: the result is sent to `127.0.0.1` on that PC, so signing in from another device does not finish. If you are connected to the PC over SSH, forward the port first with the `ssh -L` command that `ud login` shows. If the browser keeps saying it cannot connect after you approve, run `ud login --no-browser` and paste the address into a different browser on the same PC. The terminal, Claude, and Codex share the login on the same PC.

### Update

On Windows, quit the Claude, Codex, and ChatGPT apps completely before you update or uninstall.

Run `npm install -g @ultradeskai/ud@latest`, then run `ud mcp install` once more with the flag for the app you use. If the registration is already up to date, `ud` says "Already registered" and leaves it as it is. If you registered MCP through npx or changed where Node.js or `ud` is installed, this step is required. If you use a 0.2.x Claude Code plugin with automatic MCP registration, follow the migration step under [MCP clients](#mcp-clients) before re-registering. For Claude Desktop, open the new `.mcpb`. Restart the app to use the update. The npm package includes release notes in `CHANGELOG.md`.

If `ud` does not start in Claude Code or Codex after you update Node.js with a version manager such as nvm, run `ud mcp install` again with the flag for that app, then restart the app.

### Claude Desktop extension version and updates

Check the installed UltraDesk extension version under **Settings → Extensions**, in the extension's settings. That version is the version of the `ud` server the extension runs. Claude Desktop may not be able to answer when you ask it which `ud` version is connected, so check it there. In Claude Code and Codex you can ask “Which ud version is connected?”

The extension does not update automatically. To update, download the new `ud-<version>-node.mcpb` from [ultradeskai.com/download](https://ultradeskai.com/download), install it again, and restart Claude Desktop.

### Uninstall

If you only use the Claude Desktop extension, there is no `ud` command. Sign this PC out under **Sign-in sessions → UltraDesk CLI** in UltraDesk web settings, then remove the extension. To delete the leftover sign-in, remove the `ultradesk-cli` entry in Keychain Access or Credential Manager. Keep it if you also use `ud` in a terminal or Codex on this PC.

If you installed the `ud` command, follow these steps. On Windows, quit the Claude, Codex, and ChatGPT apps completely first.

1. Run `ud logout`. This also signs out the Claude Desktop extension and Codex on this PC. If the CLI cannot confirm that the server session ended, revoke it under **Sign-in sessions → UltraDesk CLI** in UltraDesk web settings.
2. Remove MCP registration from each app you configured. For Claude Code, run `claude mcp get ultradesk` in the project where you registered it to check the scope. Remove a user registration with `claude mcp remove --scope user ultradesk`. For a project-file registration, delete the `ultradesk` entry from `mcpServers` in `.mcp.json`. For Codex, run `codex mcp remove ultradesk` or remove the `[mcp_servers.ultradesk]` block from `~/.codex/config.toml`. Remove the Claude Desktop extension under **Settings → Extensions**.
3. Run `npm uninstall -g @ultradeskai/ud`. Aliases and settings stay in `~/Library/Application Support/ud` on macOS or `%APPDATA%\ud` on Windows. After removing MCP registrations, you can remove the settings directory or just its `runtime` subdirectory if you want to keep your aliases and settings.

## Commands

Run `ud devices` to find a PC number. For example, `ud connect 1` opens the viewer and `ud screenshot 1 -o now.jpg` saves one capture.

| Command | What it does |
|---|---|
| `ud login` / `ud logout` | Sign in or out. The CLI uses your OS credential store. Signing out also signs out the Claude Desktop extension, Claude Code, and Codex on this PC, which share the sign-in. |
| `ud devices` / `ud devices --online` | List PC numbers, names, operating systems, status, and last heartbeat. The online filter preserves the original device numbers. PCs owned by another user and shared with you are marked `(shared)`. |
| `ud connect 1` / `ud connect 1 3` | Open the remote-control viewer for one or more PCs in order. |
| `ud connect --os windows` | Open the viewer for a single matching PC or ask you to pick a number if more than one matches. |
| `ud screenshot 1` / `ud screenshot 1 -o now.jpg` | Save a capture in the current directory by default. The generated filename includes local time. The output reports the absolute saved path, or the path you gave with `-o`, using your OS separators. `-o` accepts an existing directory or a file name ending in `.jpg` or `.jpeg`, and overwrites a named file if it exists. Use `--max-edge` to limit the longer side in pixels, `--timeout` to set the wait in seconds, and `--open` to open saved files after all captures succeed. |
| `ud sessions` / `ud end <session-id>` | List or end active sessions. The first column contains the session ID, and creation times use local time. |
| `ud alias set 1 OfficePC` | Assign a name to a PC. Use `ud alias list` or `ud alias remove <name>` to manage aliases. |
| `ud config set screenshot_dir <path>` | Set where the assistant stores captures. The default is the `UltraDesk` folder under Downloads. Restart Claude Code or Codex after changing it. Terminal captures use `-o` or the current directory. |
| `ud doctor` / `ud doctor --live` | Check the UltraDesk installation, login, MCP registration, server address, and deep-link scheme. `--live` also checks the server response. |
| `ud mcp serve` | Start the MCP server. The client starts it for you. |
| `ud mcp install --claude-code` / `ud mcp install --codex` | Register the MCP server with Claude Code or Codex. Use both flags to register with both apps. |

If the server asks you to confirm your identity before remote control, open the displayed address, check the target PC shown there and approve. If your terminal is still waiting, return to it after you confirm. If the command already exited, rerun the command shown in its output. Older servers that use six-digit identity confirmation codes support `--code <6 digits>` and `--resend-code`. Enter the code yourself and only resend it if the email did not arrive.

When you ask an AI app to remote control one PC, approve in the browser within 40 seconds and it connects without another message. If you approve later, tell the app that you confirmed it within 2 minutes of approving.

Exit codes: `0` success, `1` failure, `2` usage error.

## MCP clients

Claude Code registers the current Node.js and `ud` executable paths. When you register through npx, the CLI copies the running package into `runtime/<version>` under your settings directory and checks the copied bundle with SHA-256. Registration and startup use the installed or copied package directly. Re-register after moving Node.js or `ud`, deleting the registered copy, or switching to a new copy. When cleanup runs, it keeps the current and previous copies and checks user settings and the current folder's `.mcp.json` before removing older copies. If a registration in another project points to a copy that was removed, re-register MCP for that project. Run `ud doctor` to find registrations created with npx through version 0.2.12.

A 0.2.x Claude Code plugin keeps its automatic MCP registration. If you used that plugin, update it to the latest plugin or disable it before running `ud mcp install --claude-code`. To also use the interpretation rules (SKILL) and commands, install the Claude Code plugin from the GitHub repository `ultradeskai/ud`. Restart Claude Code when you are done.

```sh
claude plugin marketplace add ultradeskai/ud
claude plugin install ultradesk@ultradeskai
```

To update the plugin, run `claude plugin marketplace update ultradeskai`, then `claude plugin update ultradesk@ultradeskai`, and restart Claude Code. To turn it off, run `claude plugin disable ultradesk@ultradeskai`. To remove it, run `claude plugin uninstall ultradesk@ultradeskai`. The MCP server that `ud mcp install` registered stays.

On Codex and the ChatGPT desktop app, registration uses `codex mcp add` when available and otherwise updates the MCP section in `~/.codex/config.toml`. It preserves the previous configuration in a `.bak` file and can be run again safely. If `CODEX_HOME` points to another folder, set it to an absolute path to an existing folder; `ud` then registers only through the `codex` command and does not edit that folder's `config.toml` itself.

| Tool | What it does |
|---|---|
| `ultradesk_list_devices` | List PCs. |
| `ultradesk_start_remote_control` | Open a viewer window on this PC. |
| `ultradesk_screenshot` | Return a screenshot to the assistant. |
| `ultradesk_save_screenshot` | Save or open a capture that already exists. |
| `ultradesk_session_status` / `ultradesk_list_sessions` | Check a session or list sessions. |
| `ultradesk_login` | Open the UltraDesk sign-in page in the local browser. |

The assistant passes your description to `ud`, which resolves the target PC. If more than one PC could match, the assistant asks you to select from a numbered list.

## Troubleshooting

- **A previous `ud mcp install` has not finished.** Check the lock directory shown in the error. If no other `ud` installation is running, remove that directory and retry. An interrupted install may leave the lock in place.
- **Windows reports that UltraDesk is missing.** An old viewer registration can remain after uninstalling the app. Run `ud doctor` on the PC that opens the viewer. If the app is missing, install it there and retry `ud connect`.
- **Sign-in or token refresh fails with a storage lock error.** Retry once the other `ud` command finishes. If the error persists after an interrupted run, close all `ud` commands and MCP clients using the same settings folder. Then remove only the `auth.lock` file at the path shown in the error. If saving refreshed sign-in data fails temporarily, `ud` retries the save once. If `ud doctor` reports that you are signed out, run `ud login`.
- **Windows reports that another `ud` is using the sign-in information** (`Another ud is using the sign-in information`). Close every `ud` running under this Windows account, including older versions, and Claude and Codex, which run the MCP server (`ud mcp serve`). Then retry. If it continues, run `ud doctor`: its keychain lock line shows whether the account's shared lock is available.
- **A screenshot was saved but did not open.** Check the file at the reported path before opening it. On Windows, a shared or redirected folder can prevent automatic opening. Use `-o` for CLI captures to select a local folder under your user profile that only your account can change.
- **Claude Code registration fails in a Windows project on a data drive.** Run `ud doctor` in the project to see which folder could not be verified. Use a project in a trusted local folder under your user profile, or run `ud mcp install --claude-code` from your user profile with `claude` on your PATH to register at user scope. Check the effective registration with `claude mcp get ultradesk` from your project. A project registration can take precedence.
- **On Windows, `ud mcp install` stops and says the run folder cannot be trusted.** Update to `ud` 1.0.2 or later. If it still stops, check that `ud` is installed in the default location under your user folder.
- **On Windows, `ud mcp install` says the owner or write permissions of the running `ud` cannot be trusted.** Other accounts can write to the folder that holds `ud`, which is common when npm's global folder is outside your user folder, such as directly under a drive. Installing again in the same place does not help. Move npm's global folder under your user folder. If a version manager such as nvm controls the global folder, do not change the prefix; reinstall the version manager under your user folder instead. In PowerShell, type `npm.cmd` and `ud.cmd` if running scripts is disabled.
  1. Run `npm config get prefix` and note the old folder.
  2. Remove `ud` from the old folder first: `npm uninstall -g @ultradeskai/ud`. After you change the prefix, npm no longer manages that copy.
  3. Change the prefix. In PowerShell, run `npm.cmd config set prefix "$env:APPDATA\npm"`. In Command Prompt, run `npm config set prefix "%APPDATA%\npm"`.
  4. In your PATH environment variable, put the new folder (`%APPDATA%\npm`) before the old one, then open a new terminal. Other global commands stay in the old folder, so keep it on your PATH while you use them, or install them again.
  5. Run `npm install -g @ultradeskai/ud`, then `where.exe ud`. Every path shown should be in the new folder.
  6. Run `ud mcp install` again with the flag for your app.
- **On Windows, updating or uninstalling ends with an `EBUSY` or `EPERM` error from npm.** An app is still running `ud`. Quit the Claude, Codex, and ChatGPT apps completely, then run the same command again. The version that was installed before keeps working in the meantime.
- **An AI app still uses an older `ud` after an update.** Run `ud --version` to check the CLI. If you moved `ud` or changed Node.js, register MCP again and restart the app. In Claude Desktop, reinstall the new `.mcpb`, restart Claude Desktop, and check the extension version under **Settings → Extensions**.
- **PowerShell blocks `ud.ps1`.** Run `ud.cmd` instead, for example `ud.cmd login`. You can also run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` if your policy allows it. Command Prompt and Git Bash use a different launcher.
- **Windows cannot find `ud`.** Use `npm config get prefix` to find npm's global directory. It defaults to `%APPDATA%\npm` and may differ when you use a version manager. Open a new terminal or add that directory to your PATH.
- **Korean characters look garbled in Windows PowerShell 5.1.** This affects Korean output and PC names written in Korean. When piping or capturing output, run `[Console]::OutputEncoding = [Text.Encoding]::UTF8` first or use PowerShell 7. Direct terminal output, Git Bash, and Command Prompt display the UTF-8 output as-is.
- **A company proxy is required.** `ud` relies on Node.js to read proxy environment variables. If `ud login` or another command fails with a connection error or times out, use Node.js 24 or later with `NODE_USE_ENV_PROXY=1` and `HTTPS_PROXY` set to the proxy address. If the proxy replaces certificates, set `NODE_EXTRA_CA_CERTS` to its root certificate. Start Claude Code from the terminal where you set these variables. Codex does not pass these terminal environment variables to the MCP server by default. To forward them, add `env_vars = ["NODE_USE_ENV_PROXY", "HTTPS_PROXY", "NODE_EXTRA_CA_CERTS"]` to `[mcp_servers.ultradesk]` in `~/.codex/config.toml` and start Codex from that terminal. Recheck the line after running `ud mcp install` again. The Claude Desktop extension has no matching environment configuration. Use the terminal, Claude Code, or Codex on proxy-only networks.
- **macOS asks for Keychain access.** In Keychain Access, find `ultradesk-cli` in the login keychain. Choose **Always Allow** if you want the executable to retain access; choosing **Allow** alone prompts you each time. Permission is remembered for each executable, so different Node.js executables, such as those used by Claude Desktop and the terminal, prompt separately. Updating Node.js may prompt again. If you deny access during login, run `ud login` again. On Windows, the credential is available to your Windows account under **Credential Manager → Windows Credentials**.

## Known limitations

- A laptop PC with its lid closed cannot be remotely controlled.
- MCP has no tool to end a session. Run `ud end <session-id>` in a terminal or close the viewer window.
- Supported operating systems are Windows and macOS. Linux is not supported.
- The Claude Desktop extension does not update automatically. Reinstall the new `.mcpb` to update.
- The Claude Desktop extension cannot be used on networks that reach the internet only through a company proxy. See the proxy item under [Troubleshooting](#troubleshooting).
- With a Windows roaming profile, your sign-in information can move with the profile to other PCs.
- A settings lock file left behind when `ud` ends abnormally is not removed automatically. Connections keep working, but `ud` prints a warning (`Could not save the recent connection record (the connection is fine): …`) and the recent-connection order stops updating. When no other `ud` is running, delete the lock file named in the warning.
- Security fixes, and fixes for problems that block installation or sign-in, are provided as 1.0.x releases.

## Safety and privacy

The viewer opens on the PC running `ud`. The command runs only on that PC. The server enforces the same device ownership, heartbeat, organization, seat, and plan checks for CLI and web requests. Screenshot requests show a notification on the remote PC and require the device's **Allow AI screenshots** setting. This setting is on by default. Turn it off in UltraDesk settings on that PC to block screenshots. Only the account that owns the PC can request a screenshot, and the server limits requests to 10 per minute per account.

## Privacy Policy

- **Tokens.** The browser login returns tokens that `ud` keeps in macOS Keychain or Windows Credential Manager. Tokens stay out of command-line arguments, environment variables, and logs. Signing out removes them.
- **Sign-in metadata.** UltraDesk receives the OS type, signing-in app name and version, and `ud` version for its session list and login history. The PC name stays local. The server-issued four-character display code is a nonsecret session identifier. `ud` stores it in the settings directory and removes it at logout.
- **Aliases and recent connections.** Your settings directory stores assigned names and device IDs. Device and session lists are retrieved from the server as needed and displayed without being stored.
- **Screenshots.** The server retains screenshots for 24 hours. A CLI capture saves a local file even if you open it with `--open`. MCP writes a local file only when asked to save a capture. The app does not automatically delete local files.

`ud` sends no telemetry, usage analytics, or crash reports. It sends API requests only to the UltraDesk server and opens the sign-in page in your browser. While you sign in (up to 5 minutes), `ud` receives the browser's approval on a temporary `127.0.0.1` port on this PC. Screenshot images are downloaded from a separate image store, at a temporary HTTPS address that the server provides; your sign-in information is not sent there. When you use the MCP server, tool results go to your AI provider, including any screenshots you request. Screenshots may contain confidential information. Local paths in tool results show your home folder as `~`. File names, device IDs and the email of the signed-in account can still appear. [UltraDesk privacy policy](https://ultradeskai.com/legal/privacy)

## License

Distributed under the Apache License 2.0. [License](LICENSE) · [Copyright notices](NOTICE)

## Support

Contact us at [ultradeskai.com/support](https://ultradeskai.com/support) and include the output of `ud doctor` to help diagnose the issue. If you only use the Claude Desktop extension, include the extension version and the error text shown in the chat instead.

## 한국어

원격 PC 를 터미널에서, 그리고 AI 코딩 에이전트에서 부릅니다.

```
ud connect 1                  # 1번 PC 원격제어 뷰어를 엽니다
ud screenshot 1 -o now.jpg    # 원격 PC 화면 1장
```

Claude Code·Codex CLI 에 MCP 서버로 붙이면 같은 일을 말로 시킬 수 있습니다.

> 「윈도우 PC 원격제어해줘」 → 뷰어가 뜹니다
> 「빌드 어디까지 됐는지 화면 좀 보여줘」 → 원격 화면을 모델이 직접 봅니다

Mac 에서 작업하다 Windows 테스트 PC 의 화면을 확인하고, 이상하면 그 자리에서 뷰어를 여는
흐름이 한 세션 안에서 끝납니다.

### 요구 사항

- [UltraDesk](https://ultradeskai.com) 계정 — 없으면 `ud login` 이 여는 화면에서 「Google로 계속」로 바로 만들 수 있습니다
- 연결할 PC 에 UltraDesk 가 설치되고 같은 계정으로 로그인돼 있을 것 ([가입 · 설치](https://ultradeskai.com))
- **`ud` 를 쓰는 이 PC 에도 UltraDesk 프로그램이 설치돼 있을 것** — 원격제어 화면은 이 PC 의 UltraDesk 가 띄웁니다. 없으면 `ud` 가 원격제어 전에 멈추고 [ultradeskai.com](https://ultradeskai.com) 을 열어 가입 · 설치를 안내합니다(PC 목록 · 스크린샷은 없어도 됩니다)
- macOS(Apple Silicon·Intel) 또는 Windows(x64) — Linux 는 지원하지 않습니다
- 터미널에서 쓰려면 [Node.js](https://nodejs.org) 22 이상(`node --version` 으로 확인합니다). Claude Desktop 확장은 Node 를 따로 깔지 않아도 됩니다
- 스크린샷을 찍으려면 대상 PC 의 「AI 스크린샷 허용」이 켜져 있을 것
- `ud` 는 시스템 언어를 따릅니다. 시스템 언어가 한국어면 한국어로, 그 밖에는 영어로 안내합니다 — 터미널 출력과 AI 앱에 주는 내장 MCP 서버의 글이 모두 해당합니다. 환경 변수 `UD_LANG` 으로 언어를 고정할 수 있습니다 — `ko` 면 한국어, 그 밖의 언어 값(`en` · `ja` 등)이면 영어입니다

### 설치

**터미널 · Claude Code · Codex** — Node.js 22 이상에서 설치합니다.

```
npm install -g @ultradeskai/ud
ud login
```

Windows PowerShell이 「스크립트를 실행할 수 없습니다」라고 하면 `npm.cmd install -g @ultradeskai/ud`, `ud.cmd login`처럼 `.cmd`를 붙이거나 명령 프롬프트에서 실행하세요.

macOS에서 npm 설치 권한 오류가 나면 Node 버전 관리자를 쓰거나 npm 전역 설치 경로를 본인이 쓸 수 있는 폴더로 설정하세요. 터미널에서 `ud`를 찾지 못하면 `npm config get prefix`로 전역 설치 경로를 확인하고 그 아래 `bin` 폴더를 `PATH`에 추가하세요. 설치를 마친 뒤 새 터미널에서 `ud --version`으로 확인하세요.

터미널에서만 쓴다면 여기까지면 됩니다. 대화창에서 쓰려면 쓰는 앱에 한 번 등록하고 그 앱을 다시 시작하세요.
MCP 서버를 자동 등록하던 0.2.x Claude Code 플러그인을 쓰고 있었다면, 아래 등록 명령을 실행하기 전에 최신 플러그인으로 업데이트하거나 그 플러그인을 비활성화하세요.

- Claude Code는 `ud mcp install --claude-code` — `claude` 명령이 되는 터미널에서 실행하세요. 명령이 없으면 지금 폴더에만 등록됩니다.
- Codex는 `ud mcp install --codex` — ChatGPT 데스크톱 앱도 이 명령으로 등록합니다.
- 두 앱을 모두 쓰면 `ud mcp install --claude-code --codex`

등록한 앱의 대화창에 평소 말로 부탁할 수 있습니다.

> 「내 PC 목록 보여줘」 · 「1번 PC 원격제어해줘」 · 「1번 PC 화면 보여줘」

로그인이 풀려 있으면 대화창이 로그인부터 안내합니다. 잘 안 될 때는 `ud doctor`로 UltraDesk 프로그램 설치, 로그인 상태, MCP 등록, 접속 주소와 딥링크 스킴을 점검하세요.
터미널에서 직접 하고 싶은 분은 아래 「명령」 표를 보세요.

설치하지 않고 `npx -y @ultradeskai/ud <명령>` 으로도 쓸 수 있습니다. npx 는 지금 폴더의 `node_modules` · `.npmrc` 를 먼저
따르므로, 내려받은 저장소 폴더 안에서는 쓰지 마세요.

**Claude Desktop** — [ultradeskai.com/download](https://ultradeskai.com/download) 의 **CLI for Desktop** 버튼으로
`ud-<버전>-node.mcpb` 를 받아 열면 Claude Desktop 이 확장으로 설치합니다. 파일을 열어도 설치 창이 뜨지 않으면 Claude Desktop 의
「설정 → 확장 프로그램 → 고급 설정 → 확장 프로그램 설치」에서 이 파일을 고르거나, 파일을 「확장 프로그램」 화면에 끌어다 놓아 주세요.
「설치」를 누르고 이어서 뜨는 확인 창에서 다시 「설치」를 누른 뒤, 대화에 「UltraDesk 로그인해줘」라고 말하세요.

npm 저장소에서 설치할 수 없으면 [ultradeskai.com/support/download](https://ultradeskai.com/support/download) 의 「터미널용」에서 npm 묶음(`.tgz`)을
받아, 받은 폴더에서 `npm install -g ./ultradeskai-ud-<버전>.tgz` 로 설치하세요.

#### 로그인

`ud login` 은 브라우저에서 승인하면 끝납니다. 옮겨 적을 번호가 없습니다.

1. 터미널의 **UltraDesk 로그인** 안내에 로그인 주소가 표시되고, 이 PC 의 브라우저에 그 주소가 열립니다. 자동으로 열리지 않으면 주소를 복사해 이 PC 의 브라우저에서 여세요.
2. 브라우저에서 로그인하고, 화면에 나온 계정이 맞는지 확인한 뒤 승인합니다. 2단계 인증을 켠 계정은 2단계 인증을 먼저 마칩니다. 5분 안에 끝내 주세요.
3. 브라우저에 승인을 전달했다는 화면이 나오면 그 창은 닫아도 됩니다. 터미널에 **✓ 로그인 완료**와 함께 로그인된 계정, 로그인 정보 저장 위치, 다음 명령이 표시됩니다. 다른 계정으로 승인했다면 브라우저에서 원하는 계정으로 바꾼 뒤 `ud login`을 다시 실행하세요. 서버가 표시 코드를 주면 웹의 로그인 세션 목록에서 같은 코드로 이 PC를 찾을 수 있습니다.

브라우저가 자동으로 열리지 않게 하려면 `ud login --no-browser`를 실행하세요. 표시된 주소는 **같은 PC 의 브라우저**에서 열어야 합니다 — 로그인 결과를 이 PC 의 `127.0.0.1` 로 받으므로
다른 기기에서 승인하면 끝나지 않습니다. SSH 로 접속했다면 `ud login` 이 보여 주는 `ssh -L` 명령으로 포트를 먼저 전달한 뒤, 브라우저가 있는 PC 에서 주소를 여세요.
승인 뒤 연결할 수 없다는 화면이 되풀이되면 `ud login --no-browser` 의 주소를 같은 PC 의 다른 브라우저에 붙여 넣으세요.

로그인한 뒤 위 설치 절에서 쓰는 앱에 등록하고 다시 시작하세요. 대화창에 「내 PC 목록 보여줘」 · 「회사PC 원격제어해줘」 · 「회사PC 화면 캡처해줘」처럼 부탁하면 됩니다.
Claude Desktop 확장도 같은 말로 씁니다. 로그인은 한 번만 하면 같은 PC 의 터미널 · Claude · Codex 가 함께 씁니다.
터미널에서 직접 하고 싶다면 `ud devices` 로 내 PC 목록을 보고, 목록의 번호로 `ud connect 1`(원격제어) · `ud screenshot 1`(화면 1장)을
실행합니다.

#### 업데이트

Windows에서는 Claude · Codex · ChatGPT 앱을 완전히 끝낸 뒤 업데이트하거나 제거하세요.

```
npm install -g @ultradeskai/ud@latest
```

업데이트한 뒤 쓰는 앱의 `ud mcp install` 명령을 한 번 더 실행하세요. 등록이 이미 맞으면 「이미 등록돼 있습니다」라고 알리고 그대로 둡니다. 이전에 `npx`로 `ud mcp install`을 실행했거나 Node 또는 `ud` 설치 위치를 바꿨다면 이 단계가 꼭 필요합니다.
0.2.x Claude Code 플러그인이 MCP 서버를 자동 등록했다면, 다시 등록하기 전에 [Claude Code 등록](#claude-code)의 전환 안내를 따르세요.
Claude Desktop 확장은 새 `.mcpb`를 받아 다시 열면 됩니다. 업데이트를 적용하려면 쓰는 앱을 다시 시작하세요.
바뀐 내용은 npm 꾸러미의 `CHANGELOG.md`에서 확인할 수 있습니다.

nvm 같은 버전 관리자로 Node.js를 업데이트한 뒤 Claude Code나 Codex에서 `ud`가 뜨지 않으면, 그 앱의 `ud mcp install` 명령을 다시 실행하고 앱을 다시 시작하세요.

#### Claude Desktop 확장 버전 확인과 업데이트

「설정 → 확장 프로그램」에서 UltraDesk 확장의 설정을 열면 설치된 확장 버전을 확인할 수 있습니다. 이 버전이 확장이 실행하는 `ud` 서버의 버전입니다. Claude Desktop은 대화에서 연결된 `ud` 버전을 물어도 답하지 못할 수 있으니 여기서 확인하세요. Claude Code와 Codex에서는 「지금 연결된 ud 버전이 뭐야?」라고 물으면 답합니다.

확장은 자동으로 업데이트되지 않습니다. [ultradeskai.com/download](https://ultradeskai.com/download)에서 새 `ud-<버전>-node.mcpb`를 받아 다시 설치하고 Claude Desktop을 재시작하세요.

#### 제거

Claude Desktop 확장만 쓴다면 `ud` 명령이 없습니다. UltraDesk 웹 설정 → 로그인 세션 → 「UltraDesk CLI」에서 이 PC를 로그아웃한 뒤 확장을 제거하세요. 남은 로그인 정보는 macOS 「키체인 접근」 또는 Windows 「자격 증명 관리자」에서 `ultradesk-cli` 항목을 지우면 됩니다. 같은 PC에서 터미널 `ud`나 Codex도 쓴다면 이 로그인을 함께 쓰므로 지우지 마세요.

`ud` 명령을 설치했다면 아래 순서로 제거하세요. Windows에서는 Claude · Codex · ChatGPT 앱을 먼저 완전히 끝내세요.

```
ud logout
```

이 PC의 Claude Desktop 확장과 Codex에서도 함께 로그아웃됩니다. 서버 세션 종료를 확인할 수 없다는 안내가 나오면 UltraDesk 웹 설정 → 로그인 세션 → 「UltraDesk CLI」에서 해당 세션을 종료하세요.
쓰던 앱에서 MCP 등록을 제거합니다. Claude Code CLI를 쓸 수 있다면 등록한 프로젝트 폴더에서 `claude mcp get ultradesk`를 실행해 출력의 `Scope`를 확인하세요.

- Claude Code 사용자 등록은 `claude mcp remove --scope user ultradesk`로 제거합니다. 프로젝트 파일에 등록했다면 설치가 안내한 `.mcp.json`의 `mcpServers`에서 `ultradesk` 항목만 삭제하세요.
- Codex는 `codex mcp remove ultradesk`로 제거합니다. CLI를 쓸 수 없다면 `~/.codex/config.toml`에서 `[mcp_servers.ultradesk]` 블록만 제거하세요.
- Claude Desktop은 「설정 → 확장 프로그램」에서 제거합니다.

터미널 명령은 `npm uninstall -g @ultradeskai/ud`로 제거하세요. 설정 폴더(macOS `~/Library/Application Support/ud` · Windows `%APPDATA%\ud`)에는 별칭과 설정이 남습니다.
MCP 등록을 모두 제거한 뒤 필요 없으면 설정 폴더를 지워 주세요. 별칭과 설정을 남기려면 그 아래 `runtime`에 남은 실행 사본만 지울 수 있습니다.

#### Windows 에서

- **PowerShell 이 「스크립트를 실행할 수 없습니다」라고 하면** 실행 정책이 npm 이 만든 `ud.ps1` 을 막은 것입니다. `ud.cmd` 로
  실행하거나(`ud.cmd login`), `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 로 정책을 바꾼 뒤 다시 실행해 주세요. 명령
  프롬프트와 Git Bash 는 해당하지 않습니다.
- **`ud` 를 찾을 수 없다고 하면** npm 전역 폴더가 PATH 에 없는 것입니다. 전역 폴더는 `npm config get prefix` 로 확인합니다(기본은
  `%APPDATA%\npm` 이고 fnm · nvm 을 쓰면 다른 폴더입니다). 터미널을 새로 열거나 PATH 에 그 폴더를 더해 주세요.
- **한글이 깨지면** 아래 「명령」 표 밑의 안내를 봐 주세요.

**회사 프록시를 거쳐야 인터넷에 나가는 망에서는**: `ud` 는 프록시 환경 변수를 스스로 읽지 않습니다. `ud login` 이나 다른 명령이
「네트워크 오류: connect」 · 「timeout」으로 끝나면 Node 24 이상에서 환경 변수 `NODE_USE_ENV_PROXY=1` 과 `HTTPS_PROXY`(프록시 주소)를
지정한 뒤 다시 실행해 주세요. 프록시가 인증서를 바꿔 끼우면 그 루트 인증서 파일을 `NODE_EXTRA_CA_CERTS` 로 지정합니다.

AI 에이전트가 띄우는 MCP 서버에도 같은 환경 변수가 전달돼야 하는데, 방법이 에이전트마다 다릅니다.

- **Claude Code** — 터미널에서 실행한 Claude Code 는 그 터미널의 환경 변수를 MCP 서버에 그대로 넘깁니다. 위 변수를 지정한
  터미널에서 `claude` 를 실행해 주세요.
- **Codex** — Codex 는 터미널의 환경 변수를 MCP 서버에 넘기지 않습니다. `~/.codex/config.toml` 의 `[mcp_servers.ultradesk]`
  블록에 `env_vars = ["NODE_USE_ENV_PROXY", "HTTPS_PROXY", "NODE_EXTRA_CA_CERTS"]` 줄을 더하면, Codex 를 실행한 터미널의 그
  변수들을 넘깁니다. `ud mcp install` 을 다시 실행해 등록이 바뀌면 이 줄이 지워지니, 실행한 뒤에는 줄이 남아 있는지 확인해 주세요.
- **Claude Desktop 확장** — 환경 변수를 넣는 설정이 없어 이 방법을 쓸 수 없습니다. 프록시를 거쳐야만 인터넷에 나가는 망에서는
  터미널의 `ud` 나 Claude Code · Codex 를 써 주세요.

**로그인 정보는 어디에 저장되나**: `ud` 는 로그인 정보를 파일이 아니라 OS 의 보안 저장소에만 둡니다 — 다른 프로그램이나
백업 폴더에 평문으로 남지 않게 하기 위해서입니다. 같은 PC 의 Claude · Codex 가 이 로그인을 함께 쓰고, `ud logout` 으로
지웁니다.

- **macOS — 키체인**(「키체인 접근」 앱 → 로그인 키체인 → `ultradesk-cli`). macOS 가 키체인 접근을 물으면 Mac 로그인
  암호를 넣고 「항상 허용」을 눌러 주세요(「허용」만 누르면 쓸 때마다 묻습니다). 허용은 실행 파일마다 기억됩니다 —
  Claude Desktop 확장과 터미널처럼 `ud` 를 실행하는 Node 가 다르면 각각 한 번씩 묻고, Node 를 업데이트한 뒤에도 한 번
  더 묻습니다. 확인 창에서 거부하면 로그인 정보가 저장되지 않으니 `ud login` 을 다시 실행해 주세요.
- **Windows — 자격 증명 관리자**(제어판 → 자격 증명 관리자 → Windows 자격 증명 → 이름에 `ultradesk-cli` 가 들어간
  항목). 확인 창은 뜨지 않습니다. 로그인한 Windows 계정에서만 읽을 수 있습니다.

### 명령

| 명령 | 하는 일 |
|---|---|
| `ud login` / `ud logout` | 로그인 · 로그아웃 (로그인 정보는 OS 보안 저장소에 둡니다). 로그아웃하면 같은 로그인을 쓰는 이 PC의 Claude Desktop 확장 · Claude Code · Codex에서도 로그아웃됩니다. |
| `ud devices` | PC 목록의 번호·이름·OS·상태·마지막 heartbeat를 보여 줍니다. 다른 사용자 소유 PC는 이름 옆에 `(다른 사용자 소유)`가 붙습니다. |
| `ud devices --online` | 연결 가능한 PC 만 (번호는 전체 목록 번호 그대로) |
| `ud connect 1` · `ud connect 1 3` | 원격제어 뷰어를 엽니다. 여러 대는 차례로 |
| `ud connect --os windows` | 해당 PC 가 1대면 바로 열고, 여럿이면 번호로 고르게 합니다 |
| `ud connect 1` 본인 확인 | 터미널에 표시된 주소를 열고, 브라우저에 나온 대상 PC 를 확인한 뒤 승인합니다. 유효 시각은 현지 시각으로 표시됩니다. 이전 서버가 코드 방식으로 확인하면 `--code <6자리>`와 `--resend-code`를 사용할 수 있습니다. |
| `ud screenshot 1` · `ud screenshot 1 -o now.jpg` | 원격 화면 1장을 기본으로 현재 폴더에 저장합니다. 기본 파일명에는 현지 시각이 들어가며, `저장:` 줄에는 운영체제 구분자를 쓴 절대 경로(`-o`를 쓰면 지정한 경로)가 표시됩니다. `-o`로 기존 폴더나 `.jpg` · `.jpeg`로 끝나는 파일 이름을 지정할 수 있습니다. 명시한 파일이 이미 있으면 덮어씁니다. `--max-edge`로 긴 변의 최대 픽셀 수, `--timeout`으로 캡처 결과를 기다리는 시간(초)을 지정합니다. `--open`은 캡처가 모두 성공하면 열 수 있는 저장 파일을 기본 뷰어로 엽니다. |
| `ud sessions` · `ud end <세션 ID>` | 진행 중인 세션을 보거나 끝냅니다. 세션 ID는 목록 첫 칸(`session_id`)에 있고 생성 시각은 현지 시각(`YYYY-MM-DD HH:MM`)으로 표시됩니다. |
| `ud alias set 1 회사PC` | 번호에 내 어휘로 이름을 붙입니다 (`ud alias list` · `ud alias remove <이름>`) |
| `ud config set screenshot_dir <경로>` | AI 에이전트가 스크린샷을 저장하는 폴더 (기본: 다운로드 폴더의 `UltraDesk`) — 바꾼 뒤 Claude Code·Codex 를 다시 시작하면 적용됩니다. `ud screenshot` 은 `-o` 경로 또는 지금 폴더에 저장합니다 |
| `ud doctor` · `ud doctor --live` | UltraDesk 프로그램 설치, 로그인 상태, MCP 등록, 접속 주소와 딥링크 스킴을 점검합니다. `--live`는 서버 응답도 확인합니다. |
| `ud mcp serve` | MCP 서버 — AI 에이전트가 실행합니다(직접 실행할 일은 없습니다) |
| `ud mcp install --claude-code` · `ud mcp install --codex` | 쓰는 앱에 MCP 서버를 등록합니다. 두 앱을 쓰면 두 옵션을 함께 지정하세요. |

종료 코드: `0` 성공 · `1` 실패 · `2` 사용법 오류.

> Windows: 출력은 UTF-8 입니다. **Windows PowerShell 5.1** 에서 `ud … | Select-String` 처럼 출력을 파이프로 넘기거나
> 변수 · 파일로 받으면 한글이 깨질 수 있습니다. 먼저 `[Console]::OutputEncoding = [Text.Encoding]::UTF8` 을 실행하거나(프로필에
> 두면 매번 적용됩니다) PowerShell 7 을 써 주세요. 화면에 바로 찍는 출력과 Git Bash · 명령 프롬프트는 그대로 읽힙니다.

### AI 에이전트에 붙이기

#### Claude Code

0.2.x Claude Code 플러그인은 자동 MCP 등록 설정을 유지합니다. 그 플러그인을 쓰고 있었다면 최신 플러그인으로 업데이트하거나 비활성화한 뒤 아래 명령으로 `ud`를 설치하고 MCP 서버를 등록하세요. `claude` 명령이 되는 터미널에서 실행하세요. 명령이 없으면 지금 폴더에만 등록됩니다. PowerShell이 스크립트 실행을 막으면 `npm.cmd` · `ud.cmd`로 실행하세요.

```
npm i -g @ultradeskai/ud
ud mcp install --claude-code
```

설치한 `ud` 를 그대로 등록합니다(이 Node 와 `ud` 의 절대경로 — 서버를 띄울 때 npm 을 부르지 않습니다). Node 를 다른 버전으로
바꾸면 다시 실행해 주세요. `npx` 처럼 임시 위치에서 실행했으면 지금 실행 중인 `ud` 패키지를 설정 폴더 아래 이 계정 전용 폴더
`<설정 폴더>/runtime/<버전>` 에 복사하고(복사본의 번들이 실행 중인 번들과 같은지 sha256 으로 맞춥니다) 그 사본을 같은 꼴로
등록합니다. 등록과 실행 어느 때도 npm · npx 를 부르지 않으므로 클라이언트를 연 폴더의 `node_modules` · `.npmrc` 가 끼어들지
않습니다. Windows에서도 같은 방식입니다. 사본을 정리할 때 현재와 직전 사본을 보존하고, 사용자 설정과 현재 폴더의 `.mcp.json`을 확인한 뒤 오래된 사본을 정리합니다. 다른 프로젝트에 등록한 사본이 정리됐다면 해당 프로젝트의 MCP 서버를 다시 등록하세요.
등록된 사본을 지웠거나 새 버전의 사본으로 바꾸려면 쓰는 앱의 `ud mcp install` 명령을 다시 실행하세요.
0.2.12까지의 `npx` 등록은 `ud doctor`에서 확인할 수 있습니다.

해석 규칙(SKILL)과 명령도 쓰려면 GitHub 저장소 `ultradeskai/ud`에서 플러그인을 설치하세요.
설정을 마친 뒤 Claude Code를 다시 시작하세요.

```
claude plugin marketplace add ultradeskai/ud
claude plugin install ultradesk@ultradeskai
```

플러그인을 업데이트하려면 `claude plugin marketplace update ultradeskai`, `claude plugin update ultradesk@ultradeskai`를 차례로 실행하고 Claude Code를 다시 시작하세요.
끄려면 `claude plugin disable ultradesk@ultradeskai`, 제거하려면 `claude plugin uninstall ultradesk@ultradeskai`를 실행하세요. `ud mcp install`로 등록한 MCP 서버는 남습니다.

#### Codex CLI · ChatGPT 데스크톱 앱

```
ud mcp install --codex
```

ChatGPT 데스크톱 앱도 이 명령으로 등록합니다. 등록한 뒤 앱을 다시 시작하세요.

`codex mcp add` 가 있으면 그것으로, 없으면 `~/.codex/config.toml` 을 병합합니다. 등록하는 명령은 Claude Code 와 같습니다.
기존 설정은 `.bak` 으로 보존하고, 여러 번 실행해도 같은 결과입니다.
환경 변수 `CODEX_HOME` 으로 다른 폴더를 쓴다면 이미 있는 폴더의 절대 경로로 지정하세요. 이때는 `codex` 명령으로만 등록하고, `ud` 가 그 폴더의 `config.toml` 을 직접 고치지 않습니다.

> 이전에 `npx`로 등록했거나 Node 또는 `ud` 설치 위치를 바꿨다면 새 버전에서 재등록한 뒤 앱을 다시 시작하세요.

#### MCP 툴

| 툴 | 성격 |
|---|---|
| `ultradesk_list_devices` | 조회 |
| `ultradesk_start_remote_control` | 이 PC 에 뷰어 창을 엽니다 |
| `ultradesk_screenshot` | 조회(민감) — 이미지를 돌려줍니다 |
| `ultradesk_save_screenshot` | 방금 찍은 이미지를 저장·열기 (다시 찍지 않습니다) |
| `ultradesk_session_status` · `ultradesk_list_sessions` | 조회 |
| `ultradesk_login` | 로그인이 필요할 때 이 PC 의 브라우저에 UltraDesk 로그인 창을 엽니다 |

**어느 PC 인지는 `ud` 가 판정합니다.** 모델은 사용자 말을 그대로 옮기고, 목록을 보고 PC 를
스스로 고르지 않습니다. 대상이 모호하면 툴이 번호 목록을 돌려주고 사용자에게 되묻습니다.

### 안전·프라이버시

- **원격제어는 이 PC 에 뷰어 창을 여는 것**입니다. 원격 PC 에서 명령이 실행되는 것이 아닙니다.
- **권한은 서버가 판정합니다.** 소유권·heartbeat·조직·좌석·요금제 게이트는 웹에서 버튼을
  누를 때와 같습니다. CLI 라고 우회하지 않습니다.
- **원격제어 전 본인 확인**은 서버가 안내하는 방식으로 진행합니다. 브라우저 확인 화면이 뜨면 대상 PC 를 확인하고 승인하세요.
  대화창에서 PC 한 대를 부탁했다면 40초 안에 승인하면 바로 연결되고, 그 뒤에 승인했다면 승인하고 2분 안에 「확인했어」라고 말하세요.
  터미널이 확인을 기다리고 있으면 그대로 이어집니다. 명령이 끝났다면 출력에 표시된 명령을 다시 실행하세요.
  코드 방식은 등록 이메일 또는 인증 앱의 6자리 코드로 확인합니다. 코드는 사용자가 직접 입력하고, 메일을 받지 못했을 때만 다시 보냅니다.
- **스크린샷은 민감합니다.** 캡처하면 원격 PC 에 알림이 뜨고, 장치별 「AI 스크린샷 허용」
  스위치가 꺼져 있으면 서버가 거부합니다. 이 설정은 기본으로 켜져 있습니다. 화면 캡처를 막으려면 그 PC 의 UltraDesk 설정에서 끄세요.
  캡처는 그 PC 의 소유자 계정만 요청할 수 있고, 서버가 계정마다 분당 10회로 제한합니다. 화면에 비밀정보가 있을 수 있습니다.
- **로그인 정보는 OS 보안 저장소에 둡니다**(macOS 키체인 · Windows 자격 증명 관리자). 명령행 인자나
  로그에 싣지 않습니다.

### Privacy Policy

`ud` 가 만지는 데이터는 다음이 전부입니다.

- **인증 토큰** — 브라우저 로그인으로 받아 **OS 비밀 저장소**(macOS 키체인 · Windows 자격 증명
  관리자)에 둡니다. 명령행 인자·환경변수·로그에 싣지 않습니다. 로그아웃하면 지워집니다.
- **로그인할 때 보내는 정보** — OS 종류 · 로그인한 앱 이름과 버전 · `ud` 버전을 UltraDesk 서버로 보내
  로그인 세션 목록에 표시하고 로그인 기록에 남깁니다. **PC 이름은 보내지 않습니다.** 서버가 그 로그인에
  붙여 준 4자 표시 코드는 설정 디렉터리에 두고 로그아웃하면 지웁니다(비밀이 아닙니다).
- **로컬 별칭과 최근 연결 기록** — 사용자가 붙인 이름과 device_id 를 설정 디렉터리에 둡니다.
- **장치·세션 목록** — 조회할 때마다 서버에서 받아 화면에 찍고, 저장하지 않습니다.
- **스크린샷** — 서버에 24시간 보관됩니다. 터미널의 `ud screenshot`은 기본으로 현재 폴더에 파일을 남깁니다.
  저장 위치는 `-o`로 지정할 수 있습니다. `--open`을 사용해도 먼저 이 PC에 파일을 저장합니다.
  MCP는 저장을 요청했을 때만 이 PC에 파일을 남깁니다.
  로컬 파일은 자동으로 지워지지 않습니다.

`ud` 는 **자체 텔레메트리·사용 통계·크래시 리포트를 보내지 않습니다.** API 요청은 UltraDesk 서버로만
보내고, 로그인 페이지는 브라우저로 엽니다. 로그인하는 동안(최대 5분)만 이 PC 안의 `127.0.0.1` 임시 포트로 브라우저의 승인 결과를 받습니다.
스크린샷 이미지는 서버가 알려 주는 별도 이미지 저장소의 임시 HTTPS 주소에서
받으며, 그때 로그인 정보는 보내지 않습니다.

> **AI 에이전트로 쓸 때 알아 둘 것** — MCP 서버로 붙이면 툴 결과가 그 에이전트에게 갑니다.
> 스크린샷을 찍으면 **캡처 이미지가 사용자가 쓰는 AI 제공자에게 전송됩니다.** 이것은 MCP 의
> 구조이며, 화면에 비밀정보가 있을 수 있다는 뜻입니다.
> 도구 결과에 표시되는 로컬 경로에서 홈 폴더는 `~`로 줄입니다. 파일 이름, 장치 ID, 로그인된 계정의 이메일은 보일 수 있습니다.

전문: https://ultradeskai.com/legal/privacy

### 라이선스

[Apache License 2.0](LICENSE) 으로 배포합니다. 저작권 고지는 [NOTICE](NOTICE) 에 있습니다.

### 문제 해결

- **앞선 `ud mcp install`이 끝나지 않았습니다.** `ud mcp install` 오류에 표시된 잠금 폴더 경로를 확인하세요. 실행 중인 다른 `ud` 설치가 없으면 그 잠금 폴더만 지운 뒤 다시 실행하세요. 설치가 중단되면 잠금 폴더가 남을 수 있습니다.
- **Windows에서 UltraDesk 프로그램이 없다고 나옵니다.** 앱을 제거한 뒤에도 뷰어 등록이 남을 수 있습니다. 뷰어를 여는 PC에서 `ud doctor`를 실행하세요. 앱이 없다면 그 PC에 설치한 뒤 `ud connect`를 다시 실행하세요.
- **로그인하거나 로그인 정보를 갱신할 때 저장소 잠금 오류가 납니다.** 실행 중인 다른 `ud` 명령이 끝나면 다시 시도하세요. 실행이 중단된 뒤에도 오류가 계속되면 같은 설정 폴더를 쓰는 `ud` 명령과 MCP 클라이언트를 모두 종료하세요. 그런 다음 오류에 표시된 경로의 `auth.lock` 파일만 지우세요. 갱신한 로그인 정보를 저장할 때 일시적인 오류가 나면 `ud`가 한 번 더 저장을 시도합니다. `ud doctor`에서 로그아웃 상태로 나오면 `ud login`을 실행하세요.
- **Windows에서 「다른 ud 가 로그인 정보를 쓰는 중입니다」라고 나옵니다.** 이 Windows 계정에서 실행 중인 `ud`(구판 포함)와 Claude · Codex(MCP 서버 `ud mcp serve`를 띄웁니다)를 모두 닫은 뒤 다시 시도하세요. 계속되면 `ud doctor`를 실행하세요. 「키체인 공통 잠금」 줄이 잠금을 얻을 수 있는지 보여 줍니다.
- **스크린샷은 저장됐는데 열리지 않습니다.** 결과에 표시된 경로의 파일을 확인한 뒤 여세요. Windows에서는 공유 폴더나 다른 위치로 연결된 폴더에서 자동 열기가 제한될 수 있습니다. 터미널에서 캡처할 때 `-o`로 사용자 프로필 아래의 본인 계정만 변경할 수 있는 로컬 폴더를 지정하세요.
- **Windows 데이터 드라이브의 프로젝트에서 Claude Code 등록이 실패합니다.** 프로젝트에서 `ud doctor`를 실행해 확인할 수 없었던 폴더를 찾으세요. 사용자 프로필 아래의 신뢰할 수 있는 로컬 폴더에서 프로젝트를 사용하거나, `claude`가 PATH에 있는 상태에서 사용자 프로필 폴더로 이동해 `ud mcp install --claude-code`를 실행하면 사용자 범위에 등록할 수 있습니다. 프로젝트에서 `claude mcp get ultradesk`를 실행해 실제 등록을 확인하세요. 프로젝트 등록이 우선할 수 있습니다.
- **Windows에서 `ud mcp install`이 실행 폴더를 신뢰할 수 없다며 멈춥니다.** `ud` 1.0.2 이상으로 업데이트하세요. 그래도 멈추면 `ud`를 사용자 폴더 아래 기본 위치에 설치했는지 확인하세요.
- **Windows에서 `ud mcp install`이 「실행 원본의 소유자·쓰기 권한을 신뢰할 수 없습니다」라고 합니다.** `ud`가 든 폴더에 다른 계정도 쓸 수 있다는 뜻입니다. npm 전역 폴더가 드라이브 바로 아래처럼 사용자 폴더 밖에 있을 때 흔합니다. 같은 자리에 다시 설치해도 풀리지 않으니 npm 전역 폴더를 사용자 폴더 아래로 옮기세요. nvm처럼 전역 폴더를 스스로 관리하는 도구를 쓰면 prefix를 바꾸지 말고 그 도구를 사용자 폴더 아래에 다시 설치하세요. PowerShell이 스크립트 실행을 막으면 `npm.cmd` · `ud.cmd`로 실행하세요.
  1. `npm config get prefix`로 옛 폴더를 확인해 적어 둡니다.
  2. 옛 폴더의 `ud`를 먼저 지웁니다: `npm uninstall -g @ultradeskai/ud`. prefix를 바꾼 뒤에는 npm이 옛 폴더의 `ud`를 지우지 못합니다.
  3. prefix를 바꿉니다. PowerShell에서는 `npm.cmd config set prefix "$env:APPDATA\npm"`, 명령 프롬프트에서는 `npm config set prefix "%APPDATA%\npm"`을 실행합니다.
  4. 환경 변수 PATH에서 새 폴더(`%APPDATA%\npm`)를 옛 폴더보다 앞에 두고 새 터미널을 엽니다. 전역으로 설치한 다른 명령은 옛 폴더에 남습니다. 계속 쓰려면 옛 폴더도 PATH에 남겨 두거나 그 명령을 다시 설치하세요.
  5. `npm install -g @ultradeskai/ud`로 설치한 뒤 `where.exe ud`를 실행합니다. 나오는 경로가 모두 새 폴더여야 합니다.
  6. 쓰는 앱의 `ud mcp install` 명령을 다시 실행합니다.
- **Windows에서 업데이트나 제거가 npm의 `EBUSY` 또는 `EPERM` 오류로 끝납니다.** 실행 중인 앱이 `ud`를 쓰고 있어서입니다. Claude · Codex · ChatGPT 앱을 완전히 끝낸 뒤 같은 명령을 다시 실행하세요. 그동안 먼저 설치돼 있던 버전은 그대로 동작합니다.
- **업데이트 뒤에도 AI 앱에 이전 `ud`가 연결됩니다.** `ud --version`으로 CLI 버전을 확인하세요. `ud` 위치나 Node.js 버전이 바뀌었다면 MCP 서버를 다시 등록하고 앱을 재시작하세요. Claude Desktop에서는 새 `.mcpb`를 다시 설치하고 앱을 재시작한 뒤, 「설정 → 확장 프로그램」에서 확장 버전을 확인하세요.

### 알려진 제약

- 노트북 덮개를 닫은 PC 는 원격제어할 수 없습니다.
- MCP 에는 세션을 끝내는 도구가 없습니다. 터미널에서 `ud end <세션 ID>` 를 실행하거나 뷰어 창을 닫으세요.
- 지원 OS 는 Windows 와 macOS 입니다. Linux 는 지원하지 않습니다.
- Claude Desktop 확장은 자동으로 업데이트되지 않습니다. 새 `.mcpb` 를 다시 설치해 업데이트하세요.
- 회사 프록시를 거쳐야만 인터넷에 나가는 망에서는 Claude Desktop 확장을 쓸 수 없습니다(위 「Windows 에서」의 회사 프록시 안내 참고).
- Windows 로밍 프로필을 쓰면 로그인 정보가 프로필을 따라 다른 PC 로 옮겨질 수 있습니다.
- 비정상 종료로 남은 설정 잠금 파일은 자동으로 치우지 않습니다. 연결은 계속되지만 「최근 연결 기록 실패(연결은 정상): … 잠금 대기 시간이 지났습니다」 경고가 나오고 최근 연결 순서가 갱신되지 않습니다. 다른 `ud` 가 돌고 있지 않을 때 경고에 나온 잠금 파일을 지우면 됩니다.
- 보안 수정과 설치 · 로그인을 막는 문제의 수정은 1.0.x 판으로 제공합니다.

### 지원

문제가 있으면 [ultradeskai.com/support](https://ultradeskai.com/support) 로 알려 주세요.
`ud doctor` 출력을 함께 붙이면 진단이 빠릅니다. Claude Desktop 확장만 쓴다면 확장 버전과 대화에 나온 오류 문구를 적어 주세요.
