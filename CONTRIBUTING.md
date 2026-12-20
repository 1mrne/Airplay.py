# Contributing to AirPlay

Thank you for your interest in improving AirPlay! Contributions of all kinds—bug fixes, performance improvements, documentation updates, and feature enhancements—are welcome.

## Development Setup

1. **Fork and clone** the repository:
   ```powershell
   git clone https://github.com/<your-username>/Airplay.py.git
   cd Airplay.py
   ```
2. **Create a virtual environment** (Python 3.12 recommended on Windows 10/11):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\pip install -r requirements.txt pytest
   ```
3. **Run the app** from source:
   ```powershell
   .\.venv\Scripts\python.exe AirPlay.pyw
   ```

## Running Tests & Checks

Before opening a pull request, please verify:

```powershell
# Run the test suite
.\.venv\Scripts\python.exe -m pytest -v

# Syntax-check all Python modules
.\.venv\Scripts\python.exe -m compileall -q .
```

If you modify `installer/SetupBootstrapper.cs` or `installer/app.manifest`, also verify the installer compiles cleanly:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_installer.ps1
```

## Coding Guidelines

- **Target platform:** Windows 10/11 (x64), Python 3.11+.
- **Formatting:** Follow `.editorconfig` (4-space indentation, UTF-8, LF for Python/Markdown/C#, CRLF for `.bat`/`.ps1`/`.vbs`).
- **Keep tests isolated:** Use `tempfile.TemporaryDirectory()` or pytest's `tmp_path` fixture—never commit generated test artifacts (`_pytest_tmp/`, `captures/`, `logs/`, `*.log`, `*.mp4`, etc.).
- **Preserve backwards compatibility:** Do not rename legacy migration identifiers (such as `PCAirPlayStudio` user-data migration paths, IPC server name, or single-instance mutex) without a clean migration path.
- **Security:** Keep network downloads on HTTPS with host validation (`engine_installer.py`), preserve owner-only ACLs where used, and avoid committing binaries or secrets.

## Pull Request Process

1. Create a descriptive branch from `main` (e.g., `fix/usb-reconnect-race`, `feat/audio-device-picker`).
2. Keep pull requests focused on a single concern and include unit tests for behavioral changes.
3. Wait for the Windows CI checks to pass and address any review feedback.
