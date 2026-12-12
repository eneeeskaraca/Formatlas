# Contributing to Formatlas

Thank you for your interest in contributing to Formatlas. Bug reports, feature ideas, translations, and pull requests are welcome.

## Prerequisites

- **OS:** Windows 10 or Windows 11 (x64)
- **Python:** 3.11 or newer (CI runs on Python 3.14)
- **Git**

## Local Development Setup

```powershell
git clone https://github.com/eneeeskaraca/Formatlas.git
cd Formatlas

python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

# Fetch and verify the bundled FFmpeg tools used by media tests and features
.\scripts\fetch-ffmpeg.ps1

# Launch Formatlas from source
.\.venv\Scripts\python.exe launch.py
```

## Running Checks Before Opening a Pull Request

Run linting and tests locally before pushing:

```powershell
# Lint with Ruff
.\.venv\Scripts\python.exe -m ruff check formatlas tests launch.py

# Run the Python test suite (with bundled FFmpeg)
$env:FORMATLAS_FFMPEG_DIR = "$PWD\.tmp\ffmpeg\ffmpeg-9.1-full_build\bin"
.\.venv\Scripts\python.exe -m pytest

# Compile and run C# installer maintenance tests
$csc = Join-Path $env:WINDIR 'Microsoft.NET\Framework64\v4.0.30319\csc.exe'
New-Item -Path .tmp -ItemType Directory -Force | Out-Null
& $csc /nologo /target:exe /main:MaintenanceTests /platform:x64 /out:.tmp\MaintenanceTests.exe scripts\installer\Maintenance.cs scripts\installer\Update.cs tests\MaintenanceTests.cs
.\.tmp\MaintenanceTests.exe
```

## Pull Request Guidelines

- Keep pull requests focused on a single bug fix or feature.
- Add or update tests in `tests/` for new behavior or bug fixes.
- Keep **Turkish and English** localization in sync: wrap user-facing Turkish strings with `tr()` / `N_()` from `formatlas.i18n` and add matching English translations in `formatlas/locale_en.py`.
- Never commit personal paths, secrets, build artifacts, or temporary test outputs.
- All contributions are licensed under the project's [MIT License](LICENSE).
