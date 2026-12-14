# PATCHPILOT

> Application Security Intelligence

[Portfolio](../../README.md) · [Project directory](../README.md)

| Field | Detail |
| :-- | :-- |
| Maturity | Public repository |
| Technology | Python · FastAPI · Next.js · Gemma 4 |
| Archive ID | 01 |

## Product brief

A defensive application-security tool for Python developers that connects static findings to explanations, proposed fixes, comparison and reporting.

## Capability map

- Python vulnerability scanning and credential detection
- AI-assisted explanation and proposed remediation
- Original-versus-patched code comparison and re-scanning
- Downloadable security reports

## Architecture overview

```text
Code input → static analysis → findings → AI explanation / proposed patch → review and re-scan → report.
```

## Evidence and release boundary

Public repository README documents these features. No independent runtime security audit was performed for this portfolio.

[Public source repository](https://github.com/Swastikvitthare/PatchPilot)

## Related workstreams

- **Sentinel Scan** — Python static analysis and vulnerability findings (Module)
- **SecretWatch** — Hardcoded credential and secret detection (Module)
- **Remedy AI** — AI-assisted explanation and remediation suggestions (Module)
- **PatchVerify** — Code comparison and security re-scanning (Module)
- **AuditForge** — Downloadable security analysis reports (Module)
