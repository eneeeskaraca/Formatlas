# Security Policy

## Supported Versions

Security fixes are provided for the latest release branch:

| Version | Supported |
| --- | --- |
| `0.47.x` | Yes |
| `< 0.47.0` | No |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, report them privately using one of the following channels:

1. **GitHub Security Advisories (preferred):** Open a private advisory at [github.com/eneeeskaraca/Formatlas/security/advisories/new](https://github.com/eneeeskaraca/Formatlas/security/advisories/new).
2. **Email:** Send details to `eneeeskaraca@gmail.com` with the subject `[Formatlas Security]`.

Include as much detail as possible:
- Formatlas version and installation type (`.msi`, portable `.zip`, or source)
- Affected workspace or component
- Steps to reproduce or proof of concept
- Potential impact

## Security Model Notes

- **Local-first processing:** File conversions, PDF operations, archive extraction, and metadata cleaning run locally on your machine.
- **Explicit network features:** Only **Download Video** (`yt-dlp`) and **Update Check** (GitHub Releases API) access the internet.
- **Verified updates:** In-app updates verify SHA-256 checksums before invoking the Windows Installer (`.msi`) package.
- **Third-party binaries:** Vulnerabilities in upstream bundled components (such as FFmpeg, Qt/PySide6, `yt-dlp`, or `caj2pdf`) are addressed by updating pinned versions in upcoming Formatlas releases.
