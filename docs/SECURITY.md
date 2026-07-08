# Security Notes

## Public Release Rules

This repository must never include:

- Firebase API keys from a real project.
- Database secret or legacy token.
- Firebase service account JSON.
- Wi-Fi SSID/password.
- Admin account password.
- Invite passcode used in production.
- Full private frontend/backend/firmware implementation.
- Original reports with private metadata.

## Placeholders

All examples use placeholder values:

```text
YOUR_FIREBASE_API_KEY
YOUR_FIREBASE_PROJECT_ID
YOUR_WIFI_SSID
YOUR_WIFI_PASSWORD
CHANGE_ME_INVITE_CODE
CHANGE_ME_CAMERA_RELAY_KEY
```

## Recommended Firebase Hardening

- Require Firebase Auth for dashboard data.
- Use custom claims or admin-only Cloud Functions for privileged operations.
- Keep service account files outside Git.
- Restrict Realtime Database writes to expected paths and data shapes.
- Separate `/control` from `/status` to avoid spoofed device confirmations.
- Rate-limit account creation and password request flows.
- Log admin actions to Firestore.
- Use Firebase App Check for public web clients when possible.

## GitHub Hygiene

Before publishing:

```bash
git status
git log --oneline
rg -n "secret-like-patterns"
```

If a secret was ever committed, deleting the file in a later commit is not enough. Create a clean repository from scratch or rewrite history before publishing.
