# Troubleshooting

[Install guide](INSTALL.md) · [Feature guide](WORKFLOWS.md) · [Downloads](../README.md#downloads)

| Symptom | Check or next step |
| --- | --- |
| Setup tries to download Python or dependencies | A raw ZIP is not a prepared offline installation. Use the interpreter specified in `runtime-python.json` and prepare dependencies before disconnecting. |
| Launcher stops after moving the folder | Check whether `.venv\Scripts\python.exe` starts on this PC. A moved environment can point to Python on the original host; prepare the runtime again on the destination. Keep case data separate. |
| Port 8765 is in use | Confirm which process owns the port. Don't stop an unknown service to make room; start UniThorn on another port, such as `-Port 8766`, or close the verified old instance normally. |
| LAN HTTPS shows a certificate warning | Compare the served installation and verified CA with the one you intend to trust. A changed bind address can result in regenerated credentials. Use the app's certificate workflow for the current Windows user, or use loopback. Do not bypass certificate errors. |
| A tool is missing or blocked | Check optional integration status and follow your administrator's allowlist process. Leave endpoint protection enabled. Prepared core case and report workflows do not require every optional tool. |
| A standalone review won't open the database | Close the full dashboard and use a stable local database with its original case folder. Don't remove SQLite journal or WAL files to force it open. |
| A comparison says inconclusive | Check matched scope, check outcome, and artifact provenance. Moved or changed files and incomplete coverage can prevent verification. |
| ZIP checksum differs | Download the raw file again and compare with the checksum next to that exact package. Do not extract or run a mismatched download. |

When asking for help, include package name and SHA-256, Windows version, the screen or workflow, and a short sanitized error. Do not attach real case databases, certificates or private keys, credentials, or customer evidence. Use [Security](../SECURITY.md) for suspected security vulnerabilities.
