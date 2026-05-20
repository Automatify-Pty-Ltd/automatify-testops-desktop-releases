# Automatify TestOps Desktop Releases

Public binary releases for the Automatify TestOps Desktop developer preview.

This repository intentionally contains release assets only. Source code is maintained in the private Automatify Jira TestOps monorepo.

## Download

Use the latest release:

https://github.com/Automatify-Pty-Ltd/automatify-testops-desktop-releases/releases/latest

Each release can include:

- macOS unsigned `.dmg`
- macOS unsigned `.zip`
- Windows unsigned x64 installer `.exe`
- Windows unsigned x64 `.zip`
- `checksums.txt`
- `scan-summary.txt`

## Developer Preview Status

Automatify TestOps Desktop is an early local companion for opening generated Allure HTML report ZIP attachments from Jira issues.

It is not the Atlassian Marketplace Forge app. It does not generate Allure reports, does not require Java, and does not create a backend.

## Security Notes

Current preview builds are unsigned:

- macOS may show a Gatekeeper warning.
- Windows may show a SmartScreen warning.

Check `checksums.txt` when validating downloaded files.

Release artifacts are scanned with ClamAV before publication. The raw scan output is attached as `scan-summary.txt`.

## Support

For support, contact:

support@automatify.com.au
