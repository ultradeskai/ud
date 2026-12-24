# UltraDesk for Claude Code

Ask Claude Code to list your UltraDesk PCs, open a remote-control viewer on this computer, or capture a remote screen. If several PCs match your request, choose one from the numbered list. The plugin provides the UltraDesk skill and the `/ultradesk:ud-connect` command.

## Install and register the MCP server

You need an UltraDesk account and [Node.js](https://nodejs.org) 22 or later on Windows or macOS. For remote control, install the UltraDesk app on this computer. `ud` follows your system language — Korean when it is Korean, English otherwise, in the terminal and in what the MCP server tells Claude — and `UD_LANG` chooses the language (`ko` gives Korean; any other language value, such as `en`, gives English). If you used a 0.2.x plugin that registered the MCP server automatically, update it to the latest plugin or disable it before running the registration command below.

In a terminal, install the CLI and register its MCP server with Claude Code.

```sh
npm i -g @ultradeskai/ud
ud mcp install --claude-code
```

If PowerShell says running scripts is disabled, use `npm.cmd` and `ud.cmd` instead, or use Command Prompt. Run the registration command in a terminal where `claude` works; otherwise it registers only for the current folder.

Install the skill and command from the UltraDesk marketplace, then restart Claude Code.

```sh
claude plugin marketplace add ultradeskai/ud
claude plugin install ultradesk@ultradeskai
```

To update the plugin later, run these commands and restart Claude Code.

```sh
claude plugin marketplace update ultradeskai
claude plugin update ultradesk@ultradeskai
```

To turn it off, run `claude plugin disable ultradesk@ultradeskai`. To remove it, run `claude plugin uninstall ultradesk@ultradeskai`. The MCP server registered by `ud mcp install` is separate and stays registered.

## Available tools

| Tool | What it does |
|---|---|
| `ultradesk_list_devices` | Lists PC numbers, names, operating systems, status and last heartbeat. |
| `ultradesk_start_remote_control` | Starts a session and opens the local viewer for one or more PCs. |
| `ultradesk_screenshot` | Captures the remote screen and returns the image to Claude. |
| `ultradesk_save_screenshot` | Saves or opens the image just captured without taking another screenshot. |
| `ultradesk_session_status` | Checks the status of one session. |
| `ultradesk_list_sessions` | Lists active sessions. |
| `ultradesk_login` | Opens browser sign-in. Check the account and approve in the browser to resume your request. |

## Permissions and privacy

The UltraDesk server checks permissions and decides when identity confirmation is required, just as it does in the web dashboard. Sign-in tokens stay in the operating system’s credential store.

In tool results sent to the model, `~` stands for your home folder in local paths. Device IDs and account email addresses remain visible.

Screenshots can contain sensitive information. The remote PC shows a notification when a screenshot is taken and must have **Allow AI screenshots** enabled. This setting is on by default. Turn it off in UltraDesk settings on that PC to block screenshots. Only the account that owns the PC can request a screenshot, and the server limits requests to 10 per minute per account. The server deletes captures after 24 hours. Copies you save on this computer remain until you delete them. [Privacy Policy](https://ultradeskai.com/legal/privacy) · [Support and FAQ](https://ultradeskai.com/support)

## What this plugin runs, sends, and downloads

- **Runs** — After you install the npm package and run `ud mcp install --claude-code`, Claude Code starts the registered installation on this computer as a stdio MCP server. Remote control hands an `ultradesk://remote/viewer?…` deep link to the OS so the local UltraDesk app opens the viewer. Sign-in opens your default browser. While you sign in (up to 5 minutes), `ud` receives the browser's approval on a temporary `127.0.0.1` port on this PC. If the UltraDesk app is missing, it opens `https://ultradeskai.com`.
- **Sends** — API requests go only to the UltraDesk REST API at `https://ultradeskai.com`. Sign-in tokens stay in the OS credential store and are sent nowhere else.
- **Downloads** — Screenshot images, fetched from a separate image store at a temporary HTTPS address that the server provides (no sign-in information is sent there), returned to the model and saved to a folder only when you ask. It downloads and runs no other files or code.

## Known limitations

- A laptop PC with its lid closed cannot be remotely controlled.
- MCP has no tool to end a session. Run `ud end <session-id>` in a terminal or close the viewer window.
- Windows and macOS are supported. Linux is not supported.
- With a Windows roaming profile, your sign-in information can move with the profile to other PCs.
- A settings lock file left behind when `ud` ends abnormally is not removed automatically. Connections keep working, but `ud` prints a warning (`Could not save the recent connection record (the connection is fine): …`) and the recent-connection order stops updating. When no other `ud` is running, delete the lock file named in the warning.
- Security fixes, and fixes for problems that block installation or sign-in, are provided as 1.0.x releases.

## 한국어

# UltraDesk Claude Code 플러그인

Claude Code에서 UltraDesk 도구를 쓰는 스킬과 `/ultradesk:ud-connect` 명령을 제공합니다.
MCP 서버는 설치한 `ud` CLI 를 터미널에서 직접 등록합니다. 해석 규칙과 예시는 `skills/ultradesk/SKILL.md` 에 있습니다.

## 툴 7종

| 툴 | 하는 일 | 대응 CLI |
|---|---|---|
| `ultradesk_list_devices` | 내 PC 목록 — 번호·이름·OS·상태·마지막 heartbeat | `ud devices` |
| `ultradesk_start_remote_control` | 세션을 만들고 원격제어 뷰어를 엽니다 (여러 대 가능) | `ud connect` |
| `ultradesk_screenshot` | 원격 PC 화면 1장을 캡처해 이미지로 돌려줍니다 | `ud screenshot` |
| `ultradesk_save_screenshot` | **방금 찍은** 이미지를 파일로 저장하거나 엽니다 — 다시 찍지 않습니다 | 없음 |
| `ultradesk_session_status` | 세션 하나의 상태 | `ud sessions` |
| `ultradesk_list_sessions` | 진행 중인 세션 전부 | `ud sessions` |
| `ultradesk_login` | 로그인이 필요할 때 브라우저 로그인 창을 엽니다 — 브라우저에서 계정을 확인하고 승인하면 로그인하고 원래 요청을 잇습니다 | `ud login` |

**어느 PC 인지는 `ud` 가 판정합니다.** 모델은 사용자 말(「윈도우 PC」·「1,3번」·「회사PC」)을 그대로
옮기기만 하고 목록을 보고 스스로 고르지 않습니다. 해당 PC 가 하나면 바로 진행되고, 여럿이면 툴이
되물을 번호 목록을 돌려줍니다.

## Claude Code 설치

Windows와 macOS에서 [Node.js](https://nodejs.org) 22 이상이 필요합니다. 터미널에서 `ud` 를 설치하고 MCP 서버를 등록하세요.
`ud` 는 시스템 언어를 따릅니다 — 한국어면 한국어로, 그 밖에는 영어로 안내합니다(터미널 출력과 MCP 서버가 Claude 에 주는 글 모두). 환경 변수 `UD_LANG` 으로 언어를 고정할 수 있습니다 — `ko` 면 한국어, 그 밖의 언어 값(`en` · `ja` 등)이면 영어입니다.

```sh
npm i -g @ultradeskai/ud
ud mcp install --claude-code
```

Windows PowerShell 이 「스크립트를 실행할 수 없습니다」라고 하면 `npm.cmd` · `ud.cmd` 로 실행하거나 명령 프롬프트를 쓰세요.
등록 명령은 `claude` 명령이 되는 터미널에서 실행하세요. 명령이 없으면 지금 폴더에만 등록됩니다.

스킬과 명령도 쓰려면 Claude Code 플러그인을 설치하세요.

```
claude plugin marketplace add ultradeskai/ud
claude plugin install ultradesk@ultradeskai
```

나중에 플러그인을 업데이트하려면 아래 명령을 실행하고 Claude Code를 다시 시작하세요.

```
claude plugin marketplace update ultradeskai
claude plugin update ultradesk@ultradeskai
```

끄려면 `claude plugin disable ultradesk@ultradeskai`, 제거하려면 `claude plugin uninstall ultradesk@ultradeskai`를 실행하세요. `ud mcp install`로 등록한 MCP 서버는 따로 남습니다.

저장소를 내려받아 쓰려면 `ultradeskai/ud` 자리에 그 저장소의 경로를 넣으세요(마켓플레이스 이름 `ultradeskai`).

마켓플레이스 파일은 저장소 **루트** `.claude-plugin/marketplace.json` 이고 플러그인 본체는
이 `plugin/` 디렉터리입니다(`source: "./plugin"`). 플러그인 디렉터리 자체를 `marketplace add`
하면 "Marketplace file not found" 로 실패합니다.

등록과 플러그인 설치를 마치면 Claude Code를 다시 시작하세요. 0.2.x 플러그인을 쓰고 있었다면 자동 MCP 등록이 없는 최신 플러그인으로 업데이트하거나 그 플러그인을 비활성화한 뒤 위 등록 절차를 수행하세요. 설치된 구판에는 기존 자동 실행 설정이 남아 있습니다.
`ud mcp install --claude-code` 는 Windows와 macOS 모두 설치된 Node와 `ud` 번들의 절대 경로를 등록합니다.
로그인이 필요하면 `ultradesk_login` 이 브라우저 창을 엽니다. 터미널에서는 `ud login` 으로 로그인할 수 있습니다.

> **업그레이드했다면 Claude Code·Codex 를 다시 시작해 주세요.** MCP 서버는 하니스가 띄운
> 프로세스라, 새 `ud` 를 깔아도 이미 떠 있는 구판 서버가 계속 붙어 있습니다.

## Codex CLI

플러그인 개념이 없는 Codex 는 `codex/AGENTS.snippet.md` 를 프로젝트 `AGENTS.md` 에
붙여 넣거나, `ud mcp install --codex` 로 서버만 등록해 주세요. ChatGPT 데스크톱 앱도 `ud mcp install --codex` 로 등록합니다.

## 알아 둘 것

- **원격제어는 로컬에 뷰어 창을 엽니다.** 원격 PC 에서 명령이 실행되는 것이 아닙니다.
- **스크린샷은 민감합니다.** 캡처하면 원격 PC 에 알림이 뜨고, 화면에 비밀정보가 있을 수 있습니다.
  장치별 「AI 스크린샷 허용」 스위치가 꺼져 있으면 서버가 거부합니다. 이 설정은 기본으로 켜져 있습니다. 화면 캡처를 막으려면
  그 PC 의 UltraDesk 설정에서 끄세요. 캡처는 그 PC 의 소유자 계정만 요청할 수 있고, 서버가 계정마다 분당 10회로 제한합니다.
- **권한은 서버가 판정합니다.** 소유권·heartbeat·조직·좌석·요금제 게이트는 웹에서 버튼을
  누를 때와 같습니다. 플러그인이 완화하지 않습니다.

## 이 플러그인이 실행 · 전송 · 내려받는 것

- **실행** — 사용자가 터미널에서 npm 패키지를 설치하고 `ud mcp install --claude-code` 를 실행하면,
  Claude Code가 등록된 설치본을 이 PC에서 stdio MCP 서버로 띄웁니다. 원격제어를 시작하면
  `ultradesk://remote/viewer?…` 딥링크를 OS 에 넘겨 이 PC 의 UltraDesk 앱이 뷰어를 엽니다. 로그인이 필요하면
  기본 브라우저로 로그인 창을 엽니다. 로그인하는 동안(최대 5분)만 이 PC 안의 `127.0.0.1` 임시 포트로 브라우저의 승인 결과를 받습니다.
  UltraDesk 앱이 설치돼 있는지는 설치 위치 · Spotlight(macOS) ·
  레지스트리(Windows)에서 확인하고, 없으면 설치 안내 페이지 `https://ultradeskai.com` 을 엽니다.
- **전송** — `https://ultradeskai.com` 의 UltraDesk REST API 에만 API 요청을 보냅니다: 로그인 교환 · 토큰 갱신 · 내 계정 ·
  PC 목록 · 원격제어 세션 만들기 · 세션 상태 · 세션 목록 · 스크린샷 요청 · 결과 조회. 인증 토큰은 OS 키체인에만
  두고 다른 곳으로 보내지 않습니다.
- **내려받기** — 서버가 알려 주는 별도 이미지 저장소의 임시 HTTPS 주소에서 스크린샷 이미지를 받아(로그인 정보는 보내지 않습니다) 모델에 돌려주고, 요청하면 지정 폴더(기본: 다운로드 폴더/UltraDesk)에
  저장합니다. 그 밖의 파일이나 코드를 내려받아 실행하지 않습니다.

## 알려진 제약

- 노트북 덮개를 닫은 PC 는 원격제어할 수 없습니다.
- MCP 에는 세션을 끝내는 도구가 없습니다. 터미널에서 `ud end <세션 ID>` 를 실행하거나 뷰어 창을 닫으세요.
- 지원 OS 는 Windows 와 macOS 입니다. Linux 는 지원하지 않습니다.
- Windows 로밍 프로필을 쓰면 로그인 정보가 프로필을 따라 다른 PC 로 옮겨질 수 있습니다.
- 비정상 종료로 남은 설정 잠금 파일은 자동으로 치우지 않습니다. 연결은 계속되지만 「최근 연결 기록 실패(연결은 정상): … 잠금 대기 시간이 지났습니다」 경고가 나오고 최근 연결 순서가 갱신되지 않습니다. 다른 `ud` 가 돌고 있지 않을 때 경고에 나온 잠금 파일을 지우면 됩니다.
- 보안 수정과 설치 · 로그인을 막는 문제의 수정은 1.0.x 판으로 제공합니다.

## Privacy Policy

모델에 전달되는 도구 결과에는 로컬 경로의 홈 폴더가 `~`로 표시됩니다. 장치 ID와 계정 이메일 주소는 그대로 표시됩니다.

개인정보처리방침: https://ultradeskai.com/legal/privacy — 캡처 이미지는 서버에 24시간 보관 뒤 삭제되고,
이 PC 에 저장한 파일은 자동으로 지우지 않습니다.

지원 · 문의: https://ultradeskai.com/support
