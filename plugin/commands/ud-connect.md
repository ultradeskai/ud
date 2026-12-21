---
description: Open the remote-control viewer for UltraDesk PCs — one or more numbers, names, or aliases, or leave empty to pick from available PCs. Also handles requests written in Korean.
argument-hint: [device...]
---

The user ran `/ud-connect $ARGUMENTS`. `$ARGUMENTS` is empty, or a list of device numbers (the `#` column), names or
aliases separated by commas or spaces.

If the `ultradesk_start_remote_control` tool is not available, ask the user to run `npm i -g @ultradeskai/ud` and then
`ud mcp install --claude-code` in a terminal and restart Claude Code. If Windows PowerShell blocks running scripts,
they can type `npm.cmd` and `ud.cmd` instead.

Reply in the language the user is writing in, even when tool results are in another language. Tool results are in English unless the system language is Korean; on a Korean system the same guidance arrives as Korean sentences with the same meaning.

1. Map `$ARGUMENTS` into the `targets` array (for example `1,3` → `["1","3"]`, `office-pc` → `["office-pc"]` — pass names exactly as the user wrote them; never translate a name). If it is empty,
   call without `targets`. Do not choose a `device_id` from the list yourself.
2. Call `ultradesk_start_remote_control({targets: [...]})`.
3. On `needs_selection`, show the numbered list from the result as it is, get an answer by number and call again with that number.
   On `confirm_bulk`, get the user's confirmation and call again with `confirm_bulk: true`.
4. Report the result per PC (connected · connecting · reason for rejection). Say clearly that a viewer window opened on the local PC —
   no command was run on the remote device.
5. If an error says the user is not signed in, tell the user that a sign-in page opens in this PC's browser and that they should check the account
   shown there and approve, then call `ultradesk_login({})`. It waits up to 40 seconds. On `logged_in`, tell the user which account was signed in
   and run step 2 again right away. On `opened`, the sign-in continues in the background — when the user says they approved, call it again to check
   the account. Never ask for a code in the conversation.
6. `step_up_required` is identity confirmation before remote control starts. When you call again, pass only the numbers in `retry_numbers` as `targets`.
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
