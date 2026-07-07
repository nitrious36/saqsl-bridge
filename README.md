# SARL QSL Bridge

Auto-submits every QSO you log in **Log4OM 2** or **Logger32** to the SARL
SA-QSL **"Worked All ZS"** award tracker, and shows your live award progress — so
you never have to retype a contact into the SA-QSL website again.

A small, personal Windows tool for South African radio amateurs, shared as-is by
**ZS6ORB**. Works for any SA prefix (ZS / ZR / ZT / ZU) with a mySARL account.

> Not affiliated with or endorsed by the SARL. It simply automates the same
> "Add a QSO" submission you would otherwise do by hand on the SA-QSL website.

## Download

**[⬇ Download the latest release](https://github.com/nitrious36/saqsl-bridge/releases/latest)**
 — `SaqslBridge-v1.3.5.zip`, Windows 10 (1607+) / 11, **x64**.

Self-contained: **no .NET install required**. Just unzip and run.

Verify the download (optional) — the SHA-256 is in the release notes:

```powershell
Get-FileHash .\SaqslBridge-v1.3.5.zip -Algorithm SHA256
```

## What it does

- Watches your logger and, within a few seconds of you logging a QSO, submits it
  to SA-QSL and marks it **accepted** — completely unattended.
- Captures from **Log4OM 2** (UDP) and **Logger32** (TCP) at the same time — use
  either logger, or both, with no mode switch.
- Shows your live **WAZS award progress** (worked / required / short per ZS zone).
- Submits only South African contacts (ZS / ZR / ZT / ZU); everything else is
  ignored.
- Your mySARL password is stored **encrypted for your Windows user only** (DPAPI)
  — never in a file you can read, never in plain text.

## Quick start

1. **Unzip** anywhere (e.g. `C:\SaqslBridge`). Keep the folder layout as-is.
2. Run **`SaqslBridge.App.exe`**. A short first-run **setup wizard** walks you
   through your callsign, your **SA-QSL website login** (this is the mySARL
   *website* account — not your Logger32/Log4OM login), and which logger you use.
3. Point your logger at the bridge:
   - **Log4OM 2:** Settings → Software Integration → UDP → add an *outbound* ADIF
     connection to `127.0.0.1` port **2236** (fires on "QSO added").
   - **Logger32** (v4.0.344+): right-click a Log Entry field → Setup → QSLing &
     QSO Export → tick **"Export QSO by TCP"**, then open the TCP client socket to
     `127.0.0.1` port **52005** (Logger32's default).
4. Start **`SaqslBridge.Worker.exe`** (the wizard can start it for you and set both
   to launch with Windows).
5. **Log a QSO.** Within a few seconds it shows *accepted* and appears in your
   mySARL sent list.

Full setup notes are in `README.txt` inside the download.

## Requirements

- Windows 10 (1607+) or 11, **x64**.
- **Log4OM 2** and/or **Logger32** (v4.0.344 or newer for TCP export).
- A **mySARL** account with SA-QSL access.

## Notes / limitations

- QSOs logged while the worker (or your logger's sender) isn't running are not
  picked up — make sure the tray icon is present before an operating session.
- Reconciliation against your mySARL sent list runs hourly in **report-only**
  mode by default.

## Version history

- **v1.3.5** — the SA-QSL site changed its success wording (it now auto-QSLs on
  add); the bridge now recognises it so QSOs report *accepted* correctly. First
  self-contained build (no separate .NET install needed).
- **v1.3.4** — Logger32 TCP capture support + first-run setup wizard.

## License

[MIT](LICENSE) © 2026 ZS6ORB. Shared as-is, no warranty. 73!
