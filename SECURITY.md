# Security Policy

## Supported Versions

Only the latest commit on the default branch (`main`) is maintained. Older snapshots are not supported.

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities or suspected binary tampering.

Report privately via GitHub: **Security -> Report a vulnerability** (Private Vulnerability Reporting) on this repository. Include:

- Affected file(s) and commit SHA
- Details of the issue (e.g., hash mismatch, suspicious binary behavior, malicious link, or sensitive data exposure)
- Impact assessment (confidentiality / integrity / availability)

You can expect an initial acknowledgement within 7 days. Confirmed issues will be addressed on a priority basis.

## Binary & Device Safety Scope Notes

- **Prebuilt Third-Party Binaries:** This repository distributes prebuilt Windows PE binaries (`odin3_v3.14.4/Odin3_v3.14.4.exe`, `SS_DL.dll`, `cpprest141_2_10.dll`) packaged by `odindownloader.com`. Always verify file integrity against [`SHA256SUMS`](SHA256SUMS) and scan executables before running them on a Windows host.
- **No Sensitive Device Dumps or Secrets:** Never commit device-specific backups (such as EFS, NVRAM, IMEI, or persist partitions), firmware credentials, `.env` files, API keys, or private keys. If sensitive data is accidentally committed, treat it as compromised — removing it from git history alone is not sufficient.
- **External Links:** Shortcut files (`.url`) and `Credits.txt` point to third-party download websites. Verify URLs and file checksums independently before downloading drivers or firmware.
