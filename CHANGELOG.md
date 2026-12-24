# 변경 이력

`ud`(UltraDesk CLI + MCP 서버)의 판별 변경 사항입니다. 사용자가 느끼는 변화만 적습니다.

## 1.0.2

Windows 일부 환경에서 설치 안내대로 해도 `ud`를 쓸 수 없던 문제를 고친 판입니다. 1.0.x에서는 보안 수정과 설치 · 로그인을 막는 문제의 수정을 제공합니다.

### 1.0.2에서 고친 점

- Windows 일부 환경에서 설치 안내대로 해도 `ud mcp install` · `ud login`이 되지 않던 문제를 고쳤습니다.
- 보안과 안정성을 개선했습니다.

### 1.0.1에서 올리는 경우

- 쓰는 앱(Claude Code · Codex 등)을 끝내고 `npm install -g @ultradeskai/ud@latest`로 올린 뒤, 쓰는 앱의 `ud mcp install` 명령을 한 번 더 실행하고 앱을 다시 켜세요. 등록이 이미 맞으면 「이미 등록돼 있습니다」라고 알리고 그대로 둡니다. 이미 로그인한 PC는 다시 로그인하지 않아도 되고, 설정과 별칭도 그대로 남습니다.
- 1.0.1에서 `ud login`이 실패했던 PC는 올린 뒤 `ud login`을 다시 실행하세요.
- Claude Desktop 확장은 자동으로 업데이트되지 않습니다. ultradeskai.com 다운로드에 1.0.2가 올라오면 새 `ud-1.0.2-node.mcpb`를 받아 다시 설치하고 Claude Desktop을 다시 시작하세요.

### English

1.0.2 fixes a problem where `ud` could not be used in some Windows environments even after following the install steps. 1.0.x releases provide security fixes and fixes for problems that block installation or sign-in.

Fixed in 1.0.2:

- In some Windows environments, `ud mcp install` and `ud login` did not work even after following the install steps. This is fixed.
- Security and stability improvements.

Upgrading from 1.0.1:

- Quit the apps you use, such as Claude Code and Codex, run `npm install -g @ultradeskai/ud@latest`, run `ud mcp install` once more with the flag for your app, then start the app again. If the registration is already up to date, `ud` says "Already registered" and leaves it as it is. You do not need to sign in again on a PC that is already signed in, and your settings and aliases are kept.
- If `ud login` failed on 1.0.1, run `ud login` again after updating.
- The Claude Desktop extension does not update itself. Once 1.0.2 is available on the ultradeskai.com download page, download the new `ud-1.0.2-node.mcpb`, install it again, and restart Claude Desktop.

## 1.0.1

npm에 올리는 `ud`의 첫 정식판입니다. 1.0.0은 2026-12-16에 ultradeskai.com 다운로드에만 게시했고 npm에는 올리지 않았습니다. 앞서 0.2.18을 2026-12-02에 npm과 ultradeskai.com 다운로드에 게시했고, npm에서는 이후 발행을 취소했습니다. 아래 0.2.19 · 0.2.20 절의 변경을 모두 포함합니다. 1.0.1 뒤에는 보안 수정만 1.0.x로 제공합니다.

### 1.0.1에서 고친 점

- 로그인할 때 번호를 옮겨 적지 않습니다. 터미널의 `ud login`과 대화창의 로그인 모두, 브라우저에서 계정을 확인하고 승인하면 끝납니다. 확인 문자 4자, 인증번호 8자, 터미널과 앱에서 계정을 다시 묻던 단계를 없앴습니다. 로그인한 뒤에는 어느 계정인지 전체 이메일로 알려 줍니다.
- 원격제어를 시작하기 전 웹에서 본인 확인을 할 때 확인 문자를 입력하지 않습니다. 브라우저에 나온 대상 PC를 확인하고 승인하면 됩니다.
- 대화창에서 로그인 · 본인 확인 · 원격제어가 막혔을 때 다음에 할 일을 쉬운 말로 안내합니다. `123 456`처럼 띄어 쓴 확인 코드도 받습니다.
- MCP 로그인 도중 브라우저 창을 닫아도 5분을 기다리지 않고 새 로그인 창을 열 수 있습니다.
- 대화창에서 PC 한 대의 원격제어를 부탁하고 브라우저에서 40초 안에 승인하면, 다시 말하지 않아도 바로 연결합니다. 40초가 지난 뒤 승인했다면 승인하고 2분 안에 대화창에 「확인했어」라고 말하세요.
- `ud connect`가 웹 본인 확인을 기다리는 동안 연결이 잠깐 끊겨도 끝내지 않고 이어서 확인합니다.
- PC 시계가 실제보다 빠르거나 느려도 원격제어 전 웹 본인 확인을 정해진 시간만큼 기다립니다. 종전에는 시계가 5분 넘게 빠르면 바로 만료됐습니다.
- 서버에 연결하지 못하면 로그인을 시작할 때 바로 알리고, 확인할 네트워크 · 프록시 설정을 안내합니다. 종전에는 브라우저에서 승인을 마친 뒤에야 오류가 나왔습니다.
- 대화창에서 시작한 로그인은 브라우저에서 승인한 뒤 대화창으로 돌아가라고 안내합니다. 5분이 지나 끝난 로그인을 다시 하면 앞 로그인이 끝났다는 사실도 알려 줍니다.
- 브라우저에서 승인한 뒤 나오는 마지막 화면을 UltraDesk 디자인으로 바꾸고, 이 창은 닫아도 된다고 안내합니다. 밝은 화면과 어두운 화면에 모두 맞춥니다.
- SSH로 접속한 터미널에서 브라우저를 열지 못했을 때 안내가 서로 어긋나던 문제를 고쳤습니다.
- 안내가 영어일 때 한국어로 나오던 문구를 영어로 보여 줍니다. `ud --help`와 하위 명령의 도움말, `ud doctor`의 점검 내용, `ud connect` 안내, `ud mcp install`이 등록하지 못한 이유와 참고 · 주의, 로그인 · 로그아웃 · 네트워크 오류의 이유가 해당합니다.
- Windows에서 `ud screenshot -o`로 저장할 파일이나 설정 파일이 읽기 전용이면 3초를 기다리지 않고 바로 멈추고, 읽기 전용을 해제하라고 안내합니다. 기존 파일은 그대로 둡니다.
- Claude Desktop 확장에 들어 있는 `ud`로 `ud mcp install`을 실행하면 등록할 수 없는 이유와 `npm i -g @ultradeskai/ud`로 설치하는 방법을 안내합니다.
- 대화창에서 터미널의 `ud login`이나 `ud doctor`를 안내할 때, `ud` 명령이 없는 분을 위해 설치 방법도 함께 알려 줍니다.
- Claude Code에 등록된 `ud`가 지금 설치본과 다르거나 이 폴더의 다른 등록(local 범위나 `.mcp.json`)이 먼저 쓰이면 `ud doctor`가 고치는 명령을 알려 줍니다.
- 접속 주소는 기본값인데 딥링크 스킴(`scheme`)만 바꿔 둔 설정을 `ud doctor`가 `[FAIL]`로 알리고 되돌리는 명령을 안내합니다. 이 설정에서는 다른 판의 UltraDesk가 연결을 받아 원격제어 뷰어가 뜨지 않을 수 있습니다.
- `ud doctor`의 `[FAIL]` 줄에 다음에 할 일을 적습니다. `ud mcp install`은 꺼 둔 Codex 등록에 넣을 값과 Windows에서 npm 전역 폴더를 옮기는 방법을 안내합니다.
- `ud screenshot`을 `-o` 없이 실행하면 저장한 파일을 절대 경로로 보여 줍니다.
- `claude` 명령 없이 지금 폴더에만 등록한 뒤 `ud mcp install --claude-code`를 다시 실행하면, 실패(종료 코드 1)로 끝내지 않고 이미 등록돼 있다는 사실과 모든 폴더에서 쓰도록 바꾸는 방법을 알려 줍니다.
- 환경 변수 `CODEX_HOME`으로 Codex 설정 폴더를 옮긴 경우 `ud mcp install --codex`와 `ud doctor`가 그 폴더를 봅니다. 값이 절대 경로가 아니면 등록하지 않고 이유를 알려 줍니다.
- 영어로 나오는 `ud devices` 표에서 다른 사용자 소유 PC의 이름이 짧게 잘려 구별되지 않던 문제를 고쳤습니다. 표시를 `(shared)`로 줄였습니다.
- Mac의 화면 캡처 권한 안내를 지금 macOS의 메뉴 이름(화면 및 시스템 오디오 녹음)에 맞췄습니다.
- 원격제어 화면이나 대화창에서 저장한 스크린샷을 열지 못하면 내부 명령 대신 확인할 일을 알려 줍니다.

### 1.0.1에서 바뀐 점

- Node.js 22 이상이 필요합니다.
- **호환성 안내 — 로그인.** 로그인 주소는 `ud`를 실행한 PC의 브라우저에서 열어야 합니다. 로그인 결과를 그 PC 안의 `127.0.0.1`로 받으므로, 다른 기기의 브라우저에서 승인하면 끝나지 않습니다. SSH로 접속한 PC에서는 `ud login`이 포트를 전달하는 `ssh -L` 명령을 알려 줍니다. 이미 로그인한 PC는 다시 로그인하지 않아도 됩니다.
- **호환성 안내 — 언어.** 시스템 언어가 한국어가 아니면 터미널 출력과 AI 앱에 주는 글(MCP 도구 설명 · 안내문 · 결과 · 오류)이 모두 영어로 나옵니다. 언어를 판별할 수 없을 때의 기본값도 한국어에서 영어로 바뀌었습니다. 환경 변수 `UD_LANG`으로 언어를 고정할 수 있습니다. `ko`면 한국어, 그 밖의 언어 값(`en` · `ja` 등)이면 영어이고, `ko_KR.UTF-8` · `en_US.UTF-8` 같은 POSIX 형식도 받습니다. 한국어 출력 문자열에 기대는 스크립트는 `UD_LANG=ko`를 지정하세요. 한국어 환경의 출력은 그대로입니다.
- 대화창에서 사용자가 직접 로그인해 달라고 하면 AI 앱이 로그인 도구를 부를 수 있습니다. 종전 설명은 다른 도구가 로그인이 필요하다며 실패했을 때만 부르도록 적혀 있었습니다. 그 밖에는 AI 앱이 스스로 로그인을 시작하지 않습니다.
- MCP 도구 제목을 영어로 표시합니다.
- 오류 안내 문구를 쉬운 말로 고치고, 안내에 내부 이름이 드러나지 않게 했습니다.
- Windows에서 `ud screenshot -o`로 저장할 파일이 다른 프로그램에 열려 있으면 최대 3초 동안 다시 시도합니다. 그래도 열려 있으면 기존 파일을 그대로 두고 「파일이 다른 프로그램에서 열려 있으면 닫고 다시 실행해 주세요」로 알립니다.
- `ud mcp install`이 설정은 반영했지만 이전 설정의 백업(`.bak`)을 남기지 못하면, 등록 결과 줄 끝에 「주의: 이전 설정의 백업을 남기지 못했습니다 … 설정은 반영됐습니다. 복구 후보 경로: …」를 붙이고 성공(종료 코드 0)으로 끝납니다. 종전에는 「등록하지 않았습니다」로 실패했습니다. 설치 도중 잠금이나 백업 임시 파일이 바뀐 것을 발견한 경우(또는 그 확인을 끝내지 못한 경우)는 종전대로 실패(종료 코드 1)이며, 설정이 이미 바뀌었다는 사실과 복구 후보 경로를 알립니다.
- `ud mcp install`이 Claude Code · Codex 설정 파일을 바꿀 때 내용을 디스크에 확정(fsync)한 뒤 바꿔 끼웁니다. macOS · Linux는 폴더 변경까지 확정합니다. 바꾼 직후 전원이 꺼져도 설정 파일이 비거나 잘려 남을 가능성을 줄입니다.
- 앞서 비정상 종료된 실행이 최근 연결 기록의 잠금 파일을 남겨도 MCP 연결이 매번 10초씩 멈추지 않습니다. 최근 연결 기록은 0.5초만 기다리고 경고 한 줄을 남긴 뒤 연결을 계속합니다.

### 1.0.0이나 0.2.x에서 올리는 경우

- Claude Code 플러그인을 쓰고 있었다면 1.0.1 플러그인으로 업데이트하거나 이전 플러그인을 비활성화한 뒤, 터미널에서 `ud mcp install --claude-code`를 실행하세요. 1.0.1 플러그인은 MCP 서버를 자동으로 등록하지 않습니다.
- `npx`로 `ud mcp install`을 실행했거나 Node.js 또는 `ud` 설치 위치를 바꿨다면, 새 판에서 쓰는 앱에 `ud mcp install`을 다시 실행하세요. Node.js를 22 이상으로 올린 경우도 여기에 해당합니다.
- 1.0.1이 나온 뒤에는 1.0.0과 0.2.x로 새로 로그인할 수 없습니다. 로그인하려면 1.0.1로 올리세요. 이미 로그인한 이전 판은 로그인이 끝날 때까지(최대 30일) 그대로 쓸 수 있습니다.
- 0.2.14 이하에서 로그인한 뒤 로그인 정보가 한 번도 갱신되지 않았다면 `ud login`으로 다시 로그인해야 합니다.
- Windows에서는 0.2.18 이하 구판 `ud`를 1.0.1과 함께 실행하지 마세요. 구판은 계정 공통 잠금을 쓰지 않아 두 판이 같은 계정의 로그인 정보를 동시에 바꿀 수 있습니다.
- 업데이트를 적용하려면 Claude Code · Codex 등 쓰는 앱을 다시 시작하세요.
- Claude Desktop 확장은 자동으로 업데이트되지 않습니다. 새 `ud-1.0.1-node.mcpb`를 받아 다시 설치하고 Claude Desktop을 다시 시작하세요.

### English

1.0.1 is the first general release of `ud` on npm. 1.0.0 was published only to the ultradeskai.com download page, on December 16, 2026. Version 0.2.18 was published to npm and the ultradeskai.com download page on December 2, 2026, and was later unpublished from npm. 1.0.1 includes every change listed under 0.2.19 and 0.2.20 below. After 1.0.1, only security fixes ship, as 1.0.x.

Fixed in 1.0.1:

- Sign-in no longer asks you to copy codes. Both `ud login` in a terminal and sign-in from a chat finish when you check the account in the browser and approve. The 4 confirmation characters, the 8-character code, and the extra account question in the terminal or app are gone. After signing in, `ud` shows the full email of the account.
- Identity confirmation on the web before remote control no longer asks for confirmation characters. Check the target PC shown in the browser and approve.
- Chat guidance now explains the next step in plain words when sign-in, identity confirmation, or remote control is blocked. Identity confirmation codes typed as `123 456` are accepted.
- If you close the browser window during an MCP sign-in, you can now open a new sign-in window without waiting five minutes.
- When you ask an AI app to remote control one PC and approve in the browser within 40 seconds, it connects without another message. If you approve later, tell the app that you confirmed it within 2 minutes of approving.
- If the connection drops briefly while `ud connect` waits for identity confirmation on the web, it keeps checking instead of stopping.
- Identity confirmation on the web before remote control now waits the full time even if the PC clock is fast or slow. It used to expire at once when the clock was more than five minutes fast.
- If the server cannot be reached, sign-in now says so at the start and tells you which network and proxy settings to check. The error used to appear only after you approved in the browser.
- After you approve a sign-in started from a chat, the browser now tells you to return to the chat. If an earlier sign-in ended because five minutes passed, the chat says so when you sign in again.
- The last page shown in the browser after you approve now uses the UltraDesk design and tells you that you can close the window. It follows light and dark mode.
- Over SSH, the message shown when the browser cannot be opened no longer contradicts the SSH steps above it.
- Text that stayed in Korean when messages are in English now appears in English: `ud --help` and the help of each subcommand, the details of each `ud doctor` check, `ud connect` messages, the reasons and notes that `ud mcp install` reports, and the reasons in sign-in, sign-out, and network errors.
- On Windows, if the target file of `ud screenshot -o` or a settings file is read-only, `ud` stops right away instead of waiting 3 seconds and tells you to clear the read-only attribute. The existing file is left as is.
- Running `ud mcp install` with the `ud` inside the Claude Desktop extension now explains why it cannot be registered and how to install it with `npm i -g @ultradeskai/ud`.
- When the chat suggests running `ud login` or `ud doctor` in a terminal, it now also explains how to install `ud` if you do not have the command.
- `ud doctor` now shows the command that fixes it when the `ud` registered with Claude Code differs from the installed one, or when another registration in the current folder (local scope or `.mcp.json`) takes precedence.
- `ud doctor` now reports `[FAIL]` and shows the command to restore it when the server address is the default but only the URL scheme (`scheme`) was changed. With that setting, a different UltraDesk could receive the request and the viewer might not open.
- `[FAIL]` lines in `ud doctor` now say what to do next. `ud mcp install` shows the values to enter for a disabled Codex registration and, on Windows, explains how to move npm's global folder.
- `ud screenshot` without `-o` now shows the absolute path of the saved file.
- If you registered only the current folder because the `claude` command was missing, running `ud mcp install --claude-code` again no longer fails with exit code 1. It tells you that it is already registered and how to make it available in every folder.
- If you moved the Codex settings folder with `CODEX_HOME`, `ud mcp install --codex` and `ud doctor` now use that folder. If the value is not an absolute path, `ud` does not register and tells you why.
- In the English `ud devices` table, names of PCs owned by another user are no longer cut so short that you cannot tell them apart. The mark is now `(shared)`.
- The Korean guidance for the Mac screen capture permission now uses the current macOS menu name.
- If the remote-control viewer or a screenshot saved from a chat cannot be opened, `ud` now tells you what to check instead of showing an internal command.

New in this release:

- Requires Node.js 22 or later.
- **Compatibility notice — sign-in.** Open the sign-in address in a browser on the PC that runs `ud`. The result is sent to `127.0.0.1` on that PC, so approving on another device does not finish the sign-in. On a PC you reach over SSH, `ud login` shows the `ssh -L` command that forwards the port. PCs that are already signed in stay signed in.
- **Compatibility notice — language.** When the system language is not Korean, terminal output and everything the MCP server gives to AI apps (tool descriptions, instructions, results, and errors) appear in English. The default when the language cannot be determined changed from Korean to English. Set `UD_LANG` to choose the language: `ko` gives Korean and any other language value (such as `en` or `ja`) gives English; POSIX forms such as `ko_KR.UTF-8` and `en_US.UTF-8` are accepted. Scripts that rely on Korean output strings should set `UD_LANG=ko`. Output on Korean systems is unchanged. MCP tool titles are in English.
- An AI app may now call the sign-in tool when you ask directly to be signed in. The description used to say to call it only after another tool failed because sign-in was required. Otherwise the AI app does not start a sign-in on its own.
- Error messages use plain language and no longer expose internal names.
- On Windows, `ud screenshot -o` retries for up to 3 seconds when another program has the target file open; if it is still open, the existing file is left as is and the error asks you to close the file and run the command again.
- When `ud mcp install` applied the configuration but could not keep a backup (`.bak`) of the previous one, the client is now reported as registered with a note that names the recovery file, and the command exits 0. If the installer detects that its lock or the backup staging file was changed (or cannot verify them), it still fails with exit code 1 and says the configuration was already replaced. It used to report the client as not registered.
- `ud mcp install` flushes Claude Code and Codex configuration files to disk (fsync) before swapping them in, and on macOS and Linux also flushes the folder change. A lock file left by a crashed run no longer stalls every MCP connection for 10 seconds: recording recent connections waits at most 0.5 seconds, prints one warning, and the connection continues.
- Upgrading from 1.0.0 or 0.2.x: update the Claude Code plugin to 1.0.1 or disable the old one, then run `ud mcp install --claude-code`. After 1.0.1 is released, 1.0.0 and 0.2.x can no longer start a new sign-in. Update to 1.0.1 to sign in. An earlier version that is already signed in keeps working until that sign-in ends (up to 30 days). Run `ud mcp install` again if you registered through npx or moved Node.js or `ud`. If you signed in with 0.2.14 or earlier and never refreshed, run `ud login`. On Windows, do not run 0.2.18 or earlier alongside 1.0.1. Restart your apps, and reinstall the Claude Desktop extension manually.

## 0.2.20 (외부 미게시)

- Windows에서, 또는 npx 등 임시 위치에서 실행한 `ud`로 여러 `ud mcp install`이 동시에 실행될 때, 앞선 설치가 잠금을 막 풀고 있거나 막 풀고 끝난 짧은 순간에 뒤의 설치가 기다리지 않고 「설정 잠금 대기 시간 초과」로 끝나던 문제를 고쳤습니다. Windows의 설정 잠금과 임시 위치 실행의 실행 사본 잠금이 대상이며, macOS · Linux에서 `npm i -g`로 설치한 `ud`의 설정 잠금은 종전과 같습니다.
- Windows에서 키체인 공통 잠금을 얻지 못하면 잠금 파이프 이름과 함께, 이 계정에서 실행 중인 다른 `ud`와 MCP 서버(`ud mcp serve`)를 끈 뒤 다시 시도하라고 안내합니다.
- `ud logout`이 서버 세션을 끊은 뒤 이 PC의 잠금을 얻지 못하면, 서버 세션은 끊겼고 이 PC의 로컬 로그인 정보만 남았다고 구분해 알립니다. 다른 프로세스가 잠금을 쓰고 있어 기다리다 끝난 경우에는 `ud logout`을 다시 실행하면 지운다고 안내하고, 설정 폴더의 권한 · 경로 문제라면 다시 실행하라고 하지 않고 그 원인만 알립니다.
- Windows에서 `ud doctor`가 키체인 공통 잠금을 얻을 수 있는지 한 줄로 보여 줍니다.
- npx 등 임시 위치에서 실행한 `ud mcp install`이 패키지 폴더의 쓰기 권한 때문에 등록을 건너뛰면, 그룹 · 다른 계정의 쓰기 권한을 없애거나 `npm i -g @ultradeskai/ud`로 설치한 `ud`에서 다시 실행하라고 안내합니다. 패키지 폴더가 아니라 그 위의 폴더가 원인일 수 있으면 살펴볼 상위 폴더 경로도 함께 보여 줍니다.
- 로그인 확인 문자 안내에서 「화면에 4자가 이미 보이면 같은지 확인」 덧말을 뺐습니다. 웹 로그인 화면이 확인 문자를 직접 입력받도록 바뀌었기 때문입니다.
- Windows에서 설정 · 별칭 · 최근 연결 기록 파일을 한 번 저장한 뒤부터 다음 저장이 빨라졌습니다(1회 약 1.3초 → 약 0.5초). 원격 연결 뒤 최근 연결 기록을 저장하는 시간도 그만큼 줄었습니다.

## 0.2.19 (외부 미게시)

- 계정 확인 창을 지원하는 MCP 호스트에서는 사용자가 창에 표시된 계정을 승인한 뒤 로그인 정보를 저장합니다.
- Windows에서 같은 계정의 CLI와 MCP는 설정 폴더가 달라도 사용자 SID로 정한 공통 잠금을 잡고 키체인을 변경합니다. 공통 잠금을 확보할 수 없으면 기존 자격을 보존합니다. 이 잠금을 사용하지 않는 구판 `ud`를 함께 실행하면 두 버전이 같은 계정의 자격을 동시에 변경할 수 있습니다.
- 원격제어 시 서버가 지정할 수 있는 뷰어 스킴을 운영판과 미리보기판으로 제한했습니다. 여러 PC에 연결할 때 필요한 뷰어가 없으면 같은 스킴을 쓸 나머지 PC에 세션을 만들지 않습니다.
- 원격제어가 `SEAT_REQUIRED`로 거절되면 선택한 조직과 좌석 권한을 확인하는 방법을 안내합니다.
- MCP 실행 사본을 등록하기 전에 복사할 파일의 쓰기 권한과 파일별 해시를 확인합니다.
- Windows에서 UltraDesk를 제거한 뒤 등록 정보만 남아 있어도 `ud connect`가 이 PC에 뷰어를 설치하도록 안내합니다.
- CLI와 MCP 서버가 동시에 로그인 정보를 갱신할 때, 새 자격을 저장하는 도중 일시적인 오류가 나면 저장을 한 번 더 시도합니다. 잠금 대기 시간이 계속 초과되면 같은 설정 폴더를 쓰는 CLI와 MCP 서버를 모두 종료한 뒤 안내된 경로의 `auth.lock`을 지우고 다시 시도하세요.
- 스크린샷 열기를 요청하면 저장한 파일과 폴더가 자동 열기 조건을 충족하는지 확인합니다. 네트워크 드라이브나 이동식 디스크에서는 저장 경로를 안내하므로 파일을 직접 열 수 있습니다.
- Windows 데이터 드라이브에서 프로젝트 폴더의 접근 권한을 확인할 수 없거나 다른 사용자가 경로를 바꿀 수 있으면 Claude Code의 프로젝트 등록을 중단합니다. `claude`가 PATH에 있으면 사용자 프로필 폴더로 이동해 `ud mcp install --claude-code`를 실행하여 사용자 범위에 등록할 수 있습니다.
- CLI와 MCP 서버에 포함된 JavaScript 번들의 크기를 줄였습니다.
- `ud logout`이 이 PC의 로그인 정보를 읽지 못하면 서버 세션 종료 여부를 확인할 수 없다고 알립니다. 이때 웹 설정 → 로그인 세션 → 「UltraDesk CLI」에서 세션을 종료할 수 있습니다.
- 대화형 터미널에서 `ud doctor`가 로그인 정보, UltraDesk 프로그램, MCP 등록과 실서버 점검을 시작할 때 진행 상황을 표시합니다. Claude Code 등록을 확인하지 못한 채 조회가 3초를 넘기면 직접 확인할 명령을 안내합니다.
- Claude Code 플러그인은 스킬과 명령을 제공합니다. Windows와 macOS 모두 `npm i -g @ultradeskai/ud` 뒤 `ud mcp install --claude-code`로 서버를 등록합니다.
- npm README는 영어 안내 뒤에 한국어 본문을 싣고, 패키지 설명은 영어로 제공합니다.
- AI 에이전트가 이름이나 OS 조건만으로 다른 사용자 소유 PC를 열거나 캡처하려 하면 먼저 사용자에게 되묻습니다. 목록 번호로 고르면 진행하고, 결과에 「다른 사용자 소유」 표시가 남습니다.
- AI 에이전트의 한 번 요청으로 여는 원격제어는 16대까지이고, 화면 캡처는 1분에 64건까지 요청합니다.
- Windows에서 쉼표 · 세미콜론 · 등호가 든 폴더에 `claude` · `codex`를 설치한 경우에도 `ud mcp install`과 `ud doctor`가 그 명령을 정확히 실행합니다.
- 로컬 MCP 서버 지시문에 연결된 `ud` 버전을 제공합니다. Claude Desktop 대화에서 버전을 물어볼 수 있으며, README에 확장 설정 화면의 버전 확인과 새 MCPB 재설치 방법을 안내합니다.

### 호환성 변경

- MCP 도구의 텍스트 응답에서 안내 문구와 장치 이름·서버 메시지가 별도 필드로 나옵니다. 응답을 직접 읽는 프로그램은 `message_template`의 번호에 맞춰 `untrusted_data`의 값을 표시하세요. 모델에 전달하는 로컬 파일 경로에서 사용자 홈 폴더는 `~`로 표시합니다.
- 0.2.14 이하에서 로그인한 뒤 토큰이 한 번도 갱신되지 않았다면, 다음 갱신 때 `ud login`으로 다시 로그인해야 합니다.
- Claude Code 플러그인이 MCP 서버를 자동으로 등록하지 않습니다. 플러그인을 0.2.19로 업데이트하거나 구판 플러그인을 비활성화한 뒤 터미널에서 `ud mcp install --claude-code`를 실행하고 Claude Code를 다시 시작해야 합니다. (1.0.1 에서는 위 『0.2.x에서 올리는 경우』를 따르세요.)
- `ud logout`이 이 PC의 로그인 정보를 읽지 못하면 전에는 「로그아웃 — 저장된 토큰이 없습니다」로 끝났습니다. 이제는 로그인 정보를 지운 뒤 서버 세션 종료를 확인하지 못했다고 안내합니다. 로그인 정보를 지우지도 못하면 같은 안내를 담은 오류로 종료합니다.
- `ud doctor`는 대화형 터미널에서 표준 오류(stderr)도 터미널에 연결돼 있을 때 진행 줄을 stderr에 출력합니다.
- `ud connect` · `ud screenshot`에 다른 사용자 소유 PC의 이름이나 별칭을 적으면 바로 실행하지 않고 번호로 고르게 합니다. 스크립트에서는 목록 번호나 `device_id`를 쓰세요. `--all`에 다른 사용자 소유 PC가 섞이면 대수와 무관하게 확인을 받습니다(`--yes`로 생략).
- `ud screenshot -o`의 파일 이름은 `.jpg` 또는 `.jpeg`로 끝나야 합니다. Windows에서는 네트워크 경로(`\\서버\공유`)에 저장하지 않으며, `screenshot_dir` 설정도 네트워크 경로를 받지 않습니다.
- `UD_CONFIG_DIR`은 절대 경로만 받습니다.
- 환경 변수 `NODE_TLS_REJECT_UNAUTHORIZED=0`이 설정된 상태에서는 서버에 요청을 보내지 않습니다. 회사 보안 프록시를 쓰면 `NODE_EXTRA_CA_CERTS`로 루트 인증서를 지정하세요.

## 0.2.18

2026-12-02에 npm과 ultradeskai.com 다운로드에 게시했습니다. npm에서는 이후 발행을 취소했습니다. 0.2.17에서 미리보기로 제공한 변경 사항을 포함합니다.

- `ud login`에서 브라우저 주소와 확인 문자를 따로 보여 줍니다. 로그인 완료 후에는 이메일과 사용자 ID, 로그인 정보 저장 위치, 표시 코드, 다음 할 일을 순서대로 안내합니다.
- `ud devices` 목록은 화면에 표시되는 글자 폭에 맞춰 열을 정렬합니다. 긴 이름을 줄여도 별칭과 「다른 사용자 소유」 표시는 확인할 수 있습니다.
- `ud screenshot`의 기본 파일명에는 현지 시각과 UTC 오프셋을 씁니다. 저장 경로는 입력한 상대·절대 형태를 유지하고 운영체제 구분자로 표시합니다. 경로의 줄바꿈과 탭은 대체 문자로 표시합니다.
- `ud connect`의 웹 본인 확인 안내에서 주소, 확인 문자, 현지 유효 시각을 따로 보여 줍니다. 웹에서 확인한 뒤 다시 실행하라는 안내는 오류 접두사 없이 표시합니다.
- `ud sessions`는 세션 생성 시각을 현지 날짜와 시·분으로 표시합니다. 달력에 없는 날짜는 서버가 준 값을 세척해 표시합니다.

- `ud doctor` 가 Codex 의 MCP 등록이 지금 설치된 `ud` 와 맞는지(실행 명령 · 실행 파일 · 번들) 대조합니다. 맞지 않으면 Claude Code 쪽이 정상이어도 알리고 `ud mcp install --codex` 로 다시 등록하라고 안내합니다.
- 원격제어 뷰어를 열지 못했을 때 만들어진 세션을 정리하는 명령(`ud end <세션 ID>` · `ud sessions`)을 함께 안내합니다.
- 설치 · 제거 · 업그레이드 · 로그인(`--no-browser`) · 스크린샷 저장 위치와 덮어쓰기에 대한 안내와 도움말을 사용자가 따라 하기 쉽게 고쳤습니다.
- 세션을 끝내는 안내가 넣을 값을 어디서 찾는지 함께 알려 줍니다 — `ud sessions` 로 진행 중 세션 목록을 보고, 그 첫 칸(session_id)의 값을 넣어 `ud end <세션 ID>` 를 실행합니다. `ud end --help` 와 AI 에이전트가 받는 세션 목록 · 세션 상태 안내도 같은 말로 바꿨습니다.
- Windows 설정은 임시 파일을 이 계정 전용 권한으로 만든 뒤 저장합니다. PowerShell 제한 언어 모드에서는 0.2.15에서 가능했던 설정 저장도 막힙니다. `ud config set`·별칭·최근 연결 기록·로그인 표시 코드·기타 설정 파일 쓰기에 모두 적용됩니다. 저장을 허용하려면 관리자에게 PowerShell 전체 언어 모드 예외를 요청해야 합니다.
- 로그인 표시 코드 파일을 읽지 못한 뒤 저장도 실패하면 현재 실행에서는 이전 로그인 표시 코드를 숨깁니다. 읽지 못한 파일을 새로 쓰거나 삭제하면 다른 접속 주소의 표시 코드도 사라질 수 있습니다. 해당 주소에서 다음 로그인 때 서버가 새 코드를 보내면 다시 표시됩니다.
- Windows: 저장한 스크린샷(`ud screenshot --open` · AI 에이전트)은 저장 폴더와 그 위 폴더(드라이브 루트까지)를 모두 이 계정만 바꿀 수 있을 때만 자동으로 엽니다. 그래서 보조 드라이브의 폴더에서는 저장만 하고 열지 않을 수 있으며, 그때 안내가 사용자 폴더 아래의 폴더를 쓰라고 권합니다. 네트워크 드라이브 · 공유 폴더, 그리고 경로에 재분석 지점이 붙은 폴더(OneDrive 의 파일 주문형처럼 동기화 프로그램이 표시한 폴더 등)에 저장한 스크린샷도 자동으로 열지 않고 저장만 합니다.
- 스크린샷을 저장하고도 자동으로 열 수 없을 때, 저장 위치를 바꾸거나 관리자 권한으로 만든 폴더를 일반 권한으로 다시 만드는 방법을 안내합니다. 기존 파일은 보존합니다.
- Windows에서 MCP 실행 사본을 준비할 때 드라이브 별칭이 가리키는 실제 위치의 상위 폴더도 검사합니다. `%APPDATA%` 아래의 기본 설정 폴더나 직접 지정한 설정 폴더가 네트워크 드라이브·UNC 공유에 있으면 실행 사본을 만들 수 없습니다. `UD_CONFIG_DIR`에 이 계정이 소유한 로컬 폴더의 절대 경로를 지정한 뒤 `ud mcp install`을 다시 실행하세요.

### 호환성 변경

- `ud devices --sort`는 `name`과 `registered`만 받습니다. 그 밖의 값은 사용법 오류로 종료 코드 2를 반환합니다.
- `ud devices --online`은 조건에 맞는 PC가 없으면 빈 표 대신 연결 가능한 PC가 없다는 안내와 전체 목록 명령을 출력합니다.
- `ud screenshot`에서 `-o`를 생략하면 현재 폴더에 저장했다는 안내를 표준 오류(stderr)에 출력합니다.
- `ud screenshot`의 기본 파일명은 현지 시각 뒤에 UTC 오프셋을 붙입니다. 기본 파일명을 해석하는 스크립트에 영향이 있습니다.

## 0.2.17

게시하지 않음 · preview 만

## 0.2.16

게시하지 않음

## 0.2.15

게시하지 않음

## 0.2.14

0.2.12 는 미리보기에만 게시했고 0.2.13 은 게시하지 않았습니다. 그 뒤 두 차례 보안 점검에서 찾은 문제를 이 판에서 모두 고쳤습니다.

- `ud mcp install` 이 Claude Code · Codex 에 `npx` 실행 명령을 더는 등록하지 않습니다. `npx` 로 실행해 설치하면 지금 실행 중인 `ud` 를 설정 폴더 아래 본인 전용 폴더(`runtime/<판>`)에 복사하고, Node 와 그 사본의 절대 경로로 등록합니다. 클라이언트를 연 폴더에 심어 둔 `node` · `.npmrc` 가 MCP 서버 자리에서 실행되던 문제를 막습니다. 사본에 실행에 필요한 패키지가 모두 들어 있는지 확인하고, 사본 밖 폴더의 패키지를 대신 읽지 않게 합니다. 새 판을 설치하면 직전 1판 사본은 남기고 그보다 오래된 사본을 지우며, 지운 판을 알려 줍니다.
- `ud doctor` 가 예전 `npx` 형태로 남은 MCP 등록을 찾아 `ud mcp install` 을 다시 실행하라고 알립니다.
- Windows: 공용 폴더(`%PUBLIC%` · `%ProgramData%` 등)나 드라이브 바로 아래에 둔 `ud` 는 설치본으로 보지 않고 위와 같이 본인 전용 사본으로 등록합니다.
- 원격제어 전 웹 본인 확인 주소는 접속 주소와 같은 곳일 때만 엽니다. 서버 응답에 섞인 다른 주소를 확인 화면으로 열지 않습니다.
- 설정 파일(`config.toml` · 별칭 · 최근 연결)을 다시 저장해도 좁혀 둔 접근 권한(macOS 확장 ACL · Windows 권한)이 사라지지 않습니다. Windows 는 설정 폴더를 처음 쓸 때 이 계정 전용으로 맞춥니다 — 다른 계정과 함께 쓰던 설정 폴더라면 그 공유가 끊깁니다.
- macOS: 설정 폴더가 다른 계정에게 접근 허용을 물려주게(상속 ACL) 되어 있으면 설정 파일을 쓰지 않고, 그 상속 ACL 을 걷거나 `UD_CONFIG_DIR` 을 이 계정만 쓰는 폴더로 지정하라고 알립니다.
- Windows: 새로 저장하는 파일(스크린샷 · 설정 파일 · MCP 설정의 임시 파일)을 처음부터 이 계정 전용 권한으로 만듭니다. 관리자 권한으로 실행해도 저장됩니다. 회사 보안 정책으로 PowerShell 이 제한 언어 모드인 PC 에서는 이 권한을 확인할 수 없어 `ud mcp install` 의 MCP 설정 병합 등이 실패하고, 그 까닭과 대안을 알려 줍니다.
- `screenshot_dir` · 내려받기 폴더는 절대 경로만 받습니다(`~` 시작 포함). 상대 경로면 저장 위치가 작업 폴더에 따라 바뀌므로 거부하고 바꿀 방법을 알려 줍니다.
- Claude Code 가 읽는 상위 폴더의 `.mcp.json` 에 같은 이름의 다른 서버가 있거나 그 파일을 확인할 수 없으면 `ud mcp install` · `ud doctor` 가 알립니다. 작업 폴더의 `.mcp.json` 이 하드 링크면 확인할 수 없는 파일로 봅니다.
- 화면에 내보내는 서버 문자열에서 줄을 바꾸는 특수 문자(U+2028 · U+2029)도 지웁니다.

## 0.2.12

0.2.9 · 0.2.10 · 0.2.11 은 따로 게시하지 않았고, 그 변경을 이 판에 함께 담았습니다.

- Windows: 보안 정책의 제한 언어 모드 때문에 `ud mcp install` 이 설정 파일 권한을 확인하지 못하면 그 원인을 함께 알립니다. 확인하지 못한 채 저장하지는 않습니다.
- Windows: 동기화 프로그램이나 백신이 방금 쓴 임시 설정 파일을 잠깐 잡고 있어도 짧게 다시 시도합니다. 저장에 실패하면 남은 임시 파일을 정리하고, 임시 파일 둘의 정리가 함께 실패하면 두 오류를 모두 알립니다.
- Windows: 설정을 저장하기 전에 계정 확인을 먼저 끝내, 잠금을 쥔 채 계정 확인 프로그램을 띄우지 않습니다. 동시에 실행한 다른 `ud mcp install` 이 그만큼 덜 기다립니다.
- 스크린샷 파일을 지우고 같은 이름으로 다시 만든 경우를 원래 파일로 보지 않습니다 — `ud screenshot --open` 과 AI 에이전트가 바뀐 파일을 열지 않습니다.
- 도움말에서 「두 가지」 아래 세 번호가 나오던 모호성을 줄였습니다.

- 인증 앱으로 본인 확인하는 터미널 프롬프트는 메일 재발송 대신 인증 앱의 6자리 코드를 안내합니다.
- AI 에이전트가 이미 소진된 웹 확인 요청을 6자리 코드 오류로 안내하지 않도록 도구 설명을 고쳤습니다. 웹 확인을 기다리던 중 다른 터미널에서 다시 로그인했다고 알리면 새 웹 확인 요청으로 이어갈 수 있습니다.

- 동시에 로그인하거나 로그아웃할 때 표시 코드가 다른 로그인의 코드로 바뀌거나 지워지지 않도록 기존 저장소 잠금 안에서 함께 갱신합니다. 아직 파일이 없는 대상을 가리키는 설정 링크에도 링크를 보존하며 저장합니다.
- 로그아웃 도중 갱신이 필요해져도 다른 창에서 새로 저장한 로그인으로 폐기 대상을 바꾸지 않습니다. MCP 에서 새로 로그인하면 앞 로그인의 웹 본인 확인 주소도 버립니다.
- MCP 에서 다른 PC 의 웹 본인 확인을 시작한 뒤 앞 PC 를 다시 요청하면, 만료된 확인 주소를 재사용하지 않고 새 확인 화면을 엽니다.
- 웹 본인 확인 요청을 더 쓸 수 없을 때 터미널 안내를 한 번만 표시합니다. MCP 에서 여러 PC 를 요청하면 뒤 PC 의 안내도 웹 확인 · 새 확인 필요 상황에 맞춰 알려 줍니다. 인증 앱을 쓰는 사용자의 비대화형 실행에는 메일 재발송 대신 인증 앱 코드 확인을 안내합니다.
- `ud mcp install` 이 등록하지 못한 대상이 있으면 0 이 아닌 종료 코드(1)로 끝납니다. `claude` 명령이 있는데 실행이 실패한 경우를 「명령을 찾지 못해」로 안내하지 않고, 보여 주는 명령 줄은 공백 든 경로를 인용해 복사해 붙이면 그대로 실행됩니다.
- `claude` · `codex` 가 응답하지 않을 때 `ud mcp install` 이 끝없이 기다리지 않습니다(호출마다 60초).
- 깨진 `~/.codex/config.toml` 은 건드리지 않고 파싱 실패 위치(줄 · 열)를 알립니다. BOM 이 붙은 `.mcp.json`(Windows 메모장 등)도 병합합니다.
- 응답을 받는 도중 시간이 초과되면 네트워크 시간 초과로 안내합니다. 스크린샷 대기가 서버 요청 제한에만 걸려 끝나면 그렇게 알리고, 서버가 이미지 주소를 잠시 발급하지 못한 경우는 다시 시도를 권합니다.
- 서버 응답 형태 오류 안내가 설치본에 없는 문서 대신 업데이트와 README 「지원」 절을 안내합니다.
- 별칭 · 설정 파일을 저장하는 순간 다른 `ud` 나 MCP 서버가 그 파일을 비어 있는 것으로 읽을 수 있던 문제를 고쳤습니다.
- `ud logout` 이 서버 응답을 기다리는 사이 다른 창에서 새로 로그인한 정보를 지우지 않고, 그 사실을 알립니다.
- 문법이 깨진 설정 파일의 원인이 한 번만 나오고 파일 내용을 출력에 싣지 않습니다.
- MCP 세션 목록의 `ud end` 안내는 세션 id 가 안전한 글자로만 되어 있을 때 붙습니다.
- `ud screenshot --open` 이 MCP 와 같은 검사를 거친 뒤 엽니다 — 다른 계정이 바꿀 수 있는 폴더에 저장했거나 저장 뒤 파일이 바뀌었으면 열지 않고 저장만 했다고 알립니다.
- 장치 이름이 아주 길면 화면을 캡처한 뒤 저장에서 실패하던 문제를 고쳤습니다.
- 설치 · 로그인 뒤 무엇을 하면 되는지 알려 줍니다. 명령어를 외울 필요 없이 Claude Code · Codex 대화창에 「내 PC 목록 보여줘」 · 「1번 PC 원격제어해줘」처럼 말하면 된다는 것을 `ud --help` 머리(「처음이라면」 세 단계) · `ud login` 완료 · `ud mcp install` 완료에서 안내하고, AI 에이전트도 로그인만 요청받았을 때 명령어가 아니라 말로 부탁하는 방법을 한두 줄로 안내합니다. 터미널 명령은 직접 하고 싶은 분을 위한 것으로 뒤에 둡니다.
- 원격제어 시작 전 본인 확인을 웹 화면에서 할 수 있게 준비했습니다(서버에 반영된 뒤부터 적용됩니다 — 그 전에는 지금처럼 6자리 코드를 묻습니다). 서버가 웹 확인을 요구하면 `ud connect` 와 AI 에이전트는 확인 주소와 확인 문자를 보여 주고 브라우저에 확인 화면을 엽니다. 터미널에서는 웹에서 확인하는 대로 이어서 원격제어를 시작하고(그만두려면 Ctrl-C), 터미널이 아니면 웹에서 확인한 뒤 같은 명령을 다시 실행하도록 안내합니다. AI 에이전트는 확인 코드를 대화로 받지 않습니다. 웹 확인 화면에서 요청을 거부하면 이 로그인도 해제되며, 그때는 다시 로그인하라고 안내합니다. 웹에서 한 확인이 다른 원격제어 시작에 먼저 쓰여 그 확인 요청을 더 쓸 수 없게 되면, 계속 기다리지 않고 다시 실행해 새로 확인하라고 안내합니다. 서버가 요청이 많다며 기다릴 시간을 알려 주면 그만큼 기다립니다.
- 터미널이 아닌 곳에서 실행한 `ud connect` 의 본인 확인 안내가 다시 실행할 명령의 대상을 목록 번호 대신 장치 id 로 적습니다. 번호는 PC 가 늘거나 이름이 바뀌면 다른 PC 를 가리킬 수 있습니다.
- AI 에이전트가 「접속해줘」 · 「화면 보여줘」 · 「뷰어 꺼줘」 같은 평소 말을 알아듣고 짧게 답합니다. 원격제어를 끝내 달라는 말에는 뷰어 창을 닫으면 끝난다고 안내합니다(대화창에서 바로 끝내는 기능은 아직 없습니다).
- 로그인 안내가 확인 문자 4자를 브라우저 화면에 입력하라고 말합니다(화면에 4자가 이미 보이는 동안에는 같은지 확인하면 됩니다). 터미널 · MCP 로그인 문면과 README 가 같습니다.
- Windows: `ud mcp install` 이 공백 든 폴더 경로가 역슬래시로 끝날 때 인자를 잘못 넘기던 문제를 고쳤고, 응답 없는 `claude` · `codex` 를 멈출 때 그 아래 프로세스까지 끝냅니다.
- 로그인할 때 OS 종류 · 로그인한 앱 이름과 버전 · `ud` 버전을 서버로 보내, 웹의 로그인 세션 목록에서 이 로그인이 어느 것인지 가려 볼 수 있게 합니다. PC 이름은 보내지 않습니다. 서버가 로그인마다 4자 표시 코드를 주면 로그인 완료 안내와 `ud doctor` 에 보여 주므로 웹 목록의 같은 코드와 맞춰 볼 수 있습니다(표시 코드는 서버에 반영된 뒤부터 보입니다).

## 0.2.8

- 로그인 정보를 어디에 저장했는지 알려 줍니다 — macOS 키체인 · Windows 자격 증명 관리자. `ud login` 이 끝나면 저장 위치와 지우는 방법(`ud logout`)을 안내하고, macOS 는 키체인 확인 창이 뜨기 전에 「항상 허용」을 안내합니다(Node 를 업데이트한 뒤에도 다시 안내합니다).
- 로그인 정보를 저장하지 못하면(키체인 확인 창에서 거부한 경우 등) 그 로그인의 서버 세션을 끊고 다시 로그인하라고 안내합니다.
- `ud doctor` 가 로그인 정보를 읽지 못할 때 무엇을 하면 되는지 알려 줍니다.
- `ud connect` 가 접속코드를 출력하지 않습니다 — 뷰어는 자동으로 열리고 그 코드를 넣을 일이 없습니다.
- 꺼진 PC 에 연결하려 하면 무엇을 확인할지 알려 줍니다.
- `ud doctor` 가 실패한 항목마다 다음 행동을 알리고, 쓰지 않는 도구는 참고로만 표시합니다.
- `ud mcp install` 이 등록 결과와 다시 시작 안내를 알려 줍니다.
- 설정 파일을 읽지 못하면 실제 파일 위치와 원인을 알립니다. 거부되는 접속 주소는 `ud config set app_url` 로 고칠 수 있습니다. `ud config set` 이 환경 변수의 임시 값을 설정 파일에 남기지 않습니다.
- 회사 프록시의 인증서 문제를 따로 안내하고, 프록시를 거쳐야 나가는 망에서 지정할 환경 변수를 알려 줍니다.
- 저장할 폴더가 없으면 화면을 캡처하기 전에 알립니다. 결과 조회가 순간적인 네트워크 장애를 견딥니다.
- 번호를 고른 뒤 명령이 바로 끝납니다.
- 번호가 목록 범위 밖이면 이름이 비슷한 다른 PC 로 넘어가지 않습니다.
- 스크린샷을 내려받을 때 서버가 다른 주소로 넘기면 따라가지 않습니다.
- 여러 `ud`(Claude · Codex · 터미널)가 같은 로그인 정보를 다룰 때 로그아웃 · 다시 로그인이 뒤바뀌지 않습니다.
- AI 에이전트가 방금 붙인 별칭을 바로 알아봅니다.
- 도움말에서 아직 동작하지 않는 `ud org` 와 내부 설정 키를 뺐습니다.
- 설치한 꾸러미가 번들에 이미 든 패키지를 한 번 더 받지 않습니다(`dependencies` 는 키체인 애드온 하나입니다).
- 0.2.8은 첫 npm 배포 후보였으며 운영과 npm에 게시하지 않았습니다.

## 0.2.7

- 원격제어 시작 전 본인 확인 코드를 다시 받을 수 있습니다 — 터미널 프롬프트에서 `r`, `ud connect … --resend-code`, AI 에이전트에서는 「코드 다시 보내 줘」.
- 도움말 문구를 정리했습니다.
- 번들에 포함된 패키지의 라이선스 고지를 보강했습니다.

## 0.2.6

- 원격제어 뷰어가 붙지 않으면 「열었다」고 하지 않고 원인 후보를 알려 줍니다.
- 접속 주소만 바꾸고 딥링크 스킴을 그대로 둔 설정을 알려 줍니다. 서버가 짝인 스킴을 알려 주면 그 값을 씁니다.
- 본인 확인 코드 메일이 OS 언어로 옵니다.
- 다른 사용자 소유 PC 를 목록과 선택지에 표시합니다.
- 보안을 보강했습니다(스크린샷 파일 권한 · 내려받는 주소 검사 · 터미널 출력 세척 등).

## 0.2.5

- 원격제어를 시작하기 전에 본인 확인(6자리 코드)을 합니다 — 웹 설정 「원격제어 시작 전 본인 확인 → 명령줄 도구 · MCP(AI) 접속」이 켜져 있을 때.

## 0.2.2

- `ud end <세션 ID>` 로 세션 하나만 끝낼 수 있습니다.

## 0.2.1

- PC 이름 · 별칭 비교가 대소문자와 특수 공백을 무시합니다.
- AI 에이전트 연결 안내에 로그아웃 방법을 넣었습니다.

## 0.2.0

- 기본 접속 주소가 `https://ultradeskai.com` 입니다. 0.1.x 에서 로그인한 PC 는 한 번 다시 로그인해 주세요.
