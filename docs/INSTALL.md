# Install UniThorn on Windows

[Back to downloads](../README.md#downloads) · [Troubleshooting](TROUBLESHOOTING.md)

## Choose a download

| Package | Use it for | Requirements |
| --- | --- | --- |
| [Local Runtime Kit](../downloads/UniThorn-Local-Runtime-Kit.zip) | Dashboard, case management, evidence imports, validation and reporting | Windows 10/11. First setup normally needs internet for Python dependencies; use the interpreter version in `runtime-python.json`. |
| [Standalone Validation Center](../downloads/UniThorn-Validation-Center.zip) | Read-only comparison of saved assessments and artifacts; Markdown export | Windows with existing Python 3.13 and a closed UniThorn database with its original case files. No installer or network connection is needed. |

Verify each ZIP against its matching `.sha256` file:

```powershell
$zip = 'UniThorn-Local-Runtime-Kit.zip'
$expected = ((Get-Content "$zip.sha256" -TotalCount 1) -split '\s+')[0]
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch; do not extract this download.' }
```

Change `$zip` to `UniThorn-Validation-Center.zip` for the companion. SHA-256 checks that the file matches the published checksum; it is not a digital signature.

## Start the dashboard

1. Extract the full kit to a writable folder. On a connected Windows PC, open `Run This First.cmd` for interactive setup. To prepare without starting the dashboard or bootstrapping tools, run this from the extracted folder:

   ```powershell
   & '.\Run This First.ps1' -NoStart -SkipToolBootstrap
   ```

2. Once prepared, open `Start UniThorn.cmd`. Alternatively start explicitly on loopback:

   ```powershell
   & '.\Start UniThorn.ps1' -HostName 127.0.0.1 -Port 8765
   ```

3. Follow the printed URL. The default local URL is `http://127.0.0.1:8765`. LAN binds use HTTPS; trust only the verified CA for your own installation. Review enabled schedules before opening an existing case database because the running dashboard can dispatch schedules that are due.

4. Use `Check Optional Integrations.cmd` to see what is installed. Tool setup is optional for reviewing saved reports and imports. It does not grant authorization to assess a target.

## Prepare an offline or USB copy

- Finish setup and install any needed optional utilities while connected. Copy the **prepared folder**, not just the ZIP. Keep `.venv`, `.runtime` when present, and any required local tools. Copy `data` only when you intend to transfer cases and can protect the destination.
- Verify on the destination host before relying on the kit. A venv can reference Python on the original machine even if the files are on USB. A cross-host copy may need a compatible Python install and dependency preparation while connected.
- On an offline validation run, open a fresh dashboard or review an already closed case in the standalone companion. Test an import or export using a non-sensitive fixture. Do not enable schedules or public lookups to verify startup.
- Use a new extracted folder for updates. Back up case data while the old dashboard is closed. Move case data deliberately; do not overwrite existing evidence or assume a new ZIP includes your case history.
