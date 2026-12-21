# UltraDesk remote control (AGENTS.md snippet for Codex)

When the `ultradesk` MCP server is registered in `~/.codex/config.toml` (with `ud mcp install --codex` or by hand),
these seven tools are available:

- `ultradesk_list_devices` — the user's PC list (number · name · OS · status · last heartbeat). With `online_only: true`, only PCs that can be connected to
- `ultradesk_start_remote_control` — the same as the 'Remote Control' button on the web dashboard — opens a viewer window on the local PC (several PCs allowed).
  No command is run on the remote device.
- `ultradesk_screenshot` — captures a remote PC's screen (several PCs allowed; the remote PC shows a notification). `save: true` saves it to a file;
  `open: true` saves it and then opens it in the default image viewer
- `ultradesk_save_screenshot` — saves the image just captured to a file without capturing again (`open: true` opens it)
- `ultradesk_session_status` — looks up the status by session ID (the session_id value in the `ultradesk_list_sessions` result)
- `ultradesk_list_sessions` — the user's in-progress sessions
- `ultradesk_login` — opens the sign-in page in this PC's browser when sign-in is required (the user checks the account and approves in the browser · opens nothing if already signed in)

Reply in the language the user is writing in, even when tool results are in another language. Tool results are in English unless the system language is Korean; on a Korean system the same guidance arrives as Korean sentences with the same meaning.

## Interpretation rules

1. **`ud` decides which PC is meant.** Only map what the user said into the arguments — "the Windows PC" → `os: "windows"`,
   "numbers 1 and 3" → `targets: ["1","3"]`, a name or alias → `targets: ["office PC"]` (exactly as the user said it; never translate a name), "the PCs" → `count: "some"`,
   "all" / "both" → `count: "all"`. If no specific PC was named, leave `targets` empty. Do not choose a `device_id` from the
   list and pass it yourself.
2. Numbers are those of the list shown most recently (they are not reassigned even when only online PCs are shown).
3. If the result is `needs_selection`, show the numbered list from the result text to the user as it is, get an answer by number and call
   again with that number in `targets`. Do not choose on your own.
4. On `confirm_bulk`, confirm how many PCs will be opened and call again with `confirm_bulk: true` only if the user agrees.
5. On `no_match`, pass on the reason, and ask again if the OS did not match.
6. Report results for several PCs per PC (connected / waiting / rejection code / skipped). Keep apart that a viewer opened locally and
   that no command was run on the remote device.
7. Create a screenshot file only when the user wants one — for a status question such as "Is the copy going well?", capture and only assess; for "Take a screenshot",
   explain and ask in one line whether to save; for "Save it" / "Give me the image" use `save: true`; for "Show me" use `open: true`. If they want to
   save after a capture has already been taken, do not capture again — use `ultradesk_save_screenshot`.
8. When the user is not signed in, the tool returns "Sign-in is required — open the browser sign-in page with the ultradesk_login tool" (on a Korean system a Korean sentence with the same meaning arrives) —
   open the page with `ultradesk_login`. Call it then, or when the user asks directly to be signed in; otherwise do not call it on your own. Before calling, tell the user that a sign-in page opens in this
   PC's browser and that they should check the account shown there and approve. The tool takes no arguments and waits up to 40 seconds. On `logged_in`, tell the user which account was signed in and
   carry out the original request again right away (if the user only signed in with no original request, tell them in a line or two what they can do now — list PCs ·
   remote control · screen capture). On `opened`, the sign-in continues in the background — when the user says they approved, call again to check the account.
   Never ask for a code or a password in the conversation.
9. `step_up_required` is identity confirmation before remote control starts. When you call again, pass only the numbers in `retry_numbers` as `targets`.
   - On `step_up: "confirm_in_browser"`, tell the user `confirm_url` and guide them to check the target PC shown in the browser and approve.
     Do not take a confirmation code through the conversation. When the user says they have confirmed on the web, call again without `step_up_code`.
     Create a new confirmation request with `resend_step_up_code: true` and without `step_up_code` only when the user says they already approved but the result still says it is not confirmed, says they closed the confirmation page
     or that the request expired, or explicitly says they signed out and signed in again in an external terminal while the confirmation was pending.
   - If a call made without `step_up_code` returns `step_up: "code_invalid"` with `reason: "proof_mismatch"`, tell the user a new web confirmation
     is needed, then call again without `step_up_code`. Do not ask the user for a code.
   - On `locked`, pass on the lock notice and when they can try again. Do not ask for a code or retry right away.
   - If the `reason` of `code_invalid` is `expired` or `absent`, the earlier code can no longer be used. If `method` is `totp` (authenticator app), ask for the
     new 6-digit code now shown in the app and request again with `step_up_code`. For email, request again without `step_up_code` to send a new code,
     then ask for the new code received by email and pass it as `step_up_code`.
   - On `send_wait`, pass on the reason and the resend guidance in the response, and proceed with a code only when the user already has a valid one.
   - When the response asks for a code, follow its guidance text, get the 6-digit code (registered email or authenticator app) and pass it as `step_up_code`.
     Never guess a code. Resend with `resend_step_up_code: true` and without `step_up_code` only when the user says the code email did not arrive.

## Examples

- "Open remote control on my Windows PC" → `ultradesk_start_remote_control({os: "windows"})` → opens right away if there is one · if there are several,
  show the numbered list and ask which number → "number 2" → `ultradesk_start_remote_control({targets: ["2"]})`.
- "Open numbers 1 and 3" → `ultradesk_start_remote_control({targets: ["1","3"]})`.
- "Which PCs are online now?" → `ultradesk_list_devices({online_only: true})` (no need to open a viewer).
- "Show my PCs" → `ultradesk_list_devices({})` (everything, with online/offline status).
