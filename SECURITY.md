# Security and recovery notes

This repository publishes a public static website through GitHub Pages.

## Account protection
- Enable two-factor authentication (2FA) on the GitHub account.
- Use a unique password and keep recovery codes somewhere private and offline.
- Secure the email account used for GitHub with 2FA as well.
- Never share GitHub passwords, personal access tokens, API keys, or recovery codes.
- Review authorized applications and active sessions periodically; revoke anything unfamiliar.

## Repository protection
- Keep the repository owner account private and do not add unknown collaborators.
- In GitHub repository Settings, enable branch protection or a ruleset for `main` when available:
  - Require a pull request before merging, if practical for the workflow.
  - Block force pushes and branch deletion.
  - Require status checks only after reliable checks have been configured.
- Keep a backup of the repository outside GitHub.
- Do not commit API keys, passwords, private user data, or service-account files.

## Recovery
1. If suspicious changes appear, secure the GitHub and email accounts first.
2. Review recent commits and repository collaborators / authorized applications.
3. Revert the suspicious commit or restore the last known-good backup.
4. Check GitHub Pages deployment status and confirm the published site.
5. Rotate any credentials that may have been exposed.

## Scope
These steps reduce the risk of account takeover and unauthorized repository changes. They cannot guarantee that GitHub Pages will never be unavailable, suspended, or taken offline by the hosting provider. The published site is static; this file does not create server-side authentication or protect the separate Google Apps Script projects linked from the catalog.
