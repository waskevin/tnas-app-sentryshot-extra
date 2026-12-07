# SentryShot for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://codeberg.org/SentryShot/sentryshot
- Image: `codeberg.org/sentryshot/sentryshot:v0.3.11`
- Container port: 2020
- Real NAS evidence: `publish/extra100-sentryshot-assessment-20261203.json`
- ARM64 runtime evidence: `publish/extra100-sentryshot-runtime-arm64-20261204-fixed.json`
- ARM64 screenshot: `precheck-screenshots/extra100/sentryshot/arm64/runtime-fixed.png`
- The package includes an explicit `auth_none` plugin and persists recordings under `app-storage`; this is an offline test configuration only and still requires the normal security review before submission.
- Submission status: offline_only_not_submitted
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `sentryshot-extra-tnas`, `sentryshot-extra-tnas-arm64`
- Package version: `1.0.0`
