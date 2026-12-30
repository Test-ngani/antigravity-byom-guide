# AI Setup Guide: Add FreeAI and FreeLLM API to Antigravity

How to use: copy this whole file and paste it to an AI coding agent that can
run commands on your Windows PC. The AI must ask you for the URL and key of
each provider before it starts.

![Antigravity model menu showing free models from FreeAI and FreeLLM API](screenshots/antigravity-free-models.png)

*The model menu in Antigravity after setup. The free models come from FreeAI
and FreeLLM API.*

---

## Your job

Install two OpenAI-compatible AI providers into Google Antigravity on this
Windows PC with `agy-byom`. Then create a Desktop shortcut called
"Antigravity Free AI" that starts Antigravity through `agy-byom`.

## Step 0: Ask the user first (do not skip)

Stop here. Ask the user for these four values. Do not run any install command
until the user answers.

| Provider | What to ask | Default URL | Where to get the key |
| --- | --- | --- | --- |
| FreeAI (`freeai`) | URL and API key | `https://www.freeai.com/api/v1` | https://www.freeai.com/settings/api |
| FreeLLM API (`freellmapi`) | URL and API key | `http://127.0.0.1:31415/v1` | Local app from https://github.com/tashfeenahmed/freellmapi (start it first, then copy the key from its dashboard) |

- If the user gives no URL, use the default and confirm it.
- If the user gives only one provider, set up only that one and say so.
- If the user gives no key for a provider, skip that provider and say so.

## Rules (always follow)

- Keys are secrets. Never print, echo, log, or write a key into a file.
  Pass each key only as an inline environment variable with `--api-key-env`.
  Mask keys in any output, for example: `sed -E 's/(fai_|freellmapi-)[A-Za-z0-9_-]+/\1***/g'`.
- Do not close or restart Antigravity. Do not delete any file or shortcut.
- Do not touch Google sign-in, Antigravity program files, certificates,
  firewall, or PATH. Keep the existing `Antigravity.lnk`.
- If a step fails: show the exact error (key hidden), the likely cause, and the
  fix. Retry the step at most 2 times. Then stop and report FAILED.
- Be idempotent. A second run must not add duplicate providers, duplicate
  models, or a second shortcut.
- Run commands in Git Bash on Windows. Use POSIX paths like `/c/Users/...`.
  If PowerShell is needed, write a `.ps1` file and run it with
  `powershell.exe -NoProfile -ExecutionPolicy Bypass -File script.ps1`.
- Keep replies short. Use the language of the user.

## Steps

### 1. Check the PC

- Confirm Windows. Find Antigravity, usually at
  `%LOCALAPPDATA%\Programs\Antigravity\Antigravity.exe`.
- Check if Antigravity is running (`tasklist | grep -i antigravity`).
  Do not stop it.
- Set the binary path for the next steps:
  `B="/c/Users/<name>/AppData/Local/agy-byom/bin/agy-byom.exe"`.

### 2. Check each key and build the model list

- Test each base URL (key only in an env var, never on screen):
  `curl -sS -o /dev/null -w "%{http_code}" -H "Authorization: Bearer $KEY" "$URL/models"`
  A `200` means OK. `401` or `403` means a bad key. Connection refused means
  the local FreeLLM API app is not running.
- Save the `/models` JSON to a temp file in `$TEMP`. Pick models like this:
  - Keep chat, coding, reasoning, and router models.
  - Skip embedding, image, TTS, whisper, audio, OCR, guard, moderation, and
    helper models.
  - Never add a model named `fusion`.
  - Skip models marked unavailable (for example `available: false`,
    `no_key`).
  - Maximum 150 models per provider. If the list is longer, take the first
    150 and say so.
- Delete the temp files when done.

### 3. Install agy-byom if it is missing

- Check: `"$B" --version`. If `agy-byom` is not on PATH, use the full path.
- If missing: `npx.cmd -y agy-byom@latest install --no-restart`.
  Never restart Antigravity.
- Gateway URL must be `http://127.0.0.1:24180`.
  Check: `"$B" status --json`.
- If the gateway is not running, start it with
  `"$B" serve --port 24180 --supervise` in the background, then check again.

### 4. Add each provider (one call per provider)

```bash
BYOM_API_KEY='<key>' "$B" add-provider \
  --id freeai --name "FreeAI" \
  --api openai-compatible --auth bearer \
  --base-url "<url>" \
  --api-key-env BYOM_API_KEY \
  --model "m1,m2,m3" --json
```

Do the same with `--id freellmapi --name "FreeLLM API"`.
The same `--id` updates an existing provider, so a rerun is safe.

### 5. Sync to Antigravity

```bash
"$B" sync-antigravity --unlock-orchestrator
```

### 6. Check

- `"$B" doctor --json`: expect `ok: true`, `gatewayOnline: true`,
  `inSync: true`, 2 providers, and the expected model totals.
- `"$B" test-tools --provider freeai --model auto/chat:free`
- `"$B" test-tools --provider freellmapi --model auto`
- Check the JSON `ok` field. The command can exit `0` with `ok: false`.
- HTTP 429 means the provider's upstream key is rate-limited or paused. Try
  `auto` or another model. Report it. One 429 model is not a failed install if
  other models pass.
- Run step 4 again with the same IDs and confirm the provider count stays 2.

### 7. Desktop shortcut

Create it only if it does not exist. Do not touch `Antigravity.lnk`.

1. Write the wrapper `%APPDATA%\agy-byom\launch-antigravity-hidden.vbs`:

```vbscript
Set sh = CreateObject("WScript.Shell")
sh.Run """" & sh.ExpandEnvironmentStrings("%APPDATA%") & "\agy-byom\launch-antigravity.cmd""", 0, False
```

2. Create the shortcut `Antigravity Free AI.lnk` on the Desktop. Target:
   `wscript.exe` with the wrapper path as the argument. Icon:
   `%LOCALAPPDATA%\Programs\Antigravity\Antigravity.exe,0`.
   PowerShell example:

```powershell
$desktop = [Environment]::GetFolderPath('Desktop')
$lnk = Join-Path $desktop 'Antigravity Free AI.lnk'
if (-not (Test-Path $lnk)) {
  $ws = New-Object -ComObject WScript.Shell
  $sc = $ws.CreateShortcut($lnk)
  $sc.TargetPath = Join-Path $env:WINDIR 'System32\wscript.exe'
  $sc.Arguments = '"' + (Join-Path $env:APPDATA 'agy-byom\launch-antigravity-hidden.vbs') + '"'
  $sc.IconLocation = (Join-Path $env:LOCALAPPDATA 'Programs\Antigravity\Antigravity.exe') + ',0'
  $sc.Save()
}
```

3. Do not launch the shortcut yourself. Tell the user to close Antigravity
   fully, then open it from the new shortcut and pick a model.

### 8. Final report

- Give a table: step name, OK or FAILED, one short note.
- Say what the user must do next: close Antigravity, open it from
  "Antigravity Free AI", pick a model.
- Give the undo command: `agy-byom sync-antigravity --remove`.
- If any step failed, give the exact error (key hidden), the likely cause, and
  the fix. Do not claim success for a step you did not check.
