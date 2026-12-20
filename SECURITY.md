# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in AirPlay (for example, related to the installer download/verification flow, local IPC, Win32 privilege boundaries, or dependency handling), please **do not** open a public issue.

Instead, report it privately via GitHub's **Private Vulnerability Reporting** feature on the repository's **Security** tab (`https://github.com/1mrne/Airplay.py/security/advisories/new`).

Please include:
- A clear description of the issue and its potential impact.
- Minimal reproduction steps or a proof of concept.
- Your Windows version, Python version, and the commit/release affected.

## Security Design Notes

- **No bundled executables:** This repository contains source code only. Third-party runtimes (`UxPlay`, `GStreamer`, `FFmpeg`, `Python`) are downloaded directly from upstream sources over HTTPS.
- **Host allowlisting:** Runtime downloads in `engine_installer.py` are restricted to HTTPS and validated against allowed upstream hosts.
- **Least privilege:** The setup bootstrapper runs with `requestedExecutionLevel="asInvoker"` (`installer/app.manifest`) and only prompts when elevated network diagnostics/repair is explicitly invoked.
- **Local runtime isolation:** Generated certificates (`*.pem`), settings (`config.json`), captures, and logs are excluded from version control and ignored by `.gitignore`.
