# Security & 2FA

Thank you for caring about security — this project aims to be friendly, open, and secure. This document summarizes simple, practical steps we expect from maintainers and contributors to keep the project and everyone involved safe.

## Two-Factor Authentication (2FA)
- All maintainers and contributors with write access should enable 2FA on their GitHub accounts.
- Recommended 2FA methods:
  - Hardware security key (e.g., YubiKey) — strongest protection.
  - Authenticator apps (Authy, Google Authenticator, etc.) on a trusted device.
- Keep at least one backup method available (a second authenticator or a hardware key).

## Recovery & Backup
- Save GitHub recovery codes immediately after enabling 2FA. Store them in a password manager or printed backup in a secure place.
- If you use an authenticator app, consider backing up the app or using an app that supports multi-device sync (e.g., Authy) so you can recover easily.
- If you lose access and run out of recovery options, follow GitHub’s account recovery process or contact GitHub Support.

## Automation & CI
- Do not embed passwords, personal access tokens (PATs), or private keys in repository files.
- Use SSH keys or PATs with the minimum required scopes for automation.
- Store secrets in CI or repository secrets (e.g., GitHub Actions secrets) and rotate them regularly.
- Prefer fine-grained PATs and short lifetimes when possible.

## Reporting Security Issues
- For vulnerabilities or security-sensitive issues, avoid disclosing details in public issues.
- Use GitHub Security Advisories (recommended) or contact the repository owners directly.
- When reporting, include clear reproduction steps, affected versions, and an optional suggestion for mitigation.

## Good Practices
- Review and limit repository collaborators to trusted accounts.
- Regularly review and revoke unused tokens, keys, or service accounts.
- Keep third-party dependencies up-to-date and monitor for advisories.

Thank you — following these simple steps keeps your work and your contributors safe while still making it easy to collaborate and have fun.
