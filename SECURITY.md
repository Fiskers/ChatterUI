# Security Policy

## Supported versions

Security fixes should target the latest published ChatterUI release.

## Reporting a vulnerability

Do not report suspected vulnerabilities in a public issue.

Use GitHub's **Security** tab and **Report a vulnerability** when private
vulnerability reporting is available. Otherwise, contact the original
maintainer through a verified channel listed on their GitHub profile.

Include the affected app version, Android/iOS version, reproduction steps,
impact, and a minimal proof of concept. Use test accounts and test data only.

Never submit real API keys, provider tokens, private chats, character data,
model files containing private information, device identifiers, or unredacted
logs. Revoke any credential that may have been exposed.

## Sensitive areas

Changes involving these areas require additional review:

- storage and display of conversations and character data;
- API keys and requests to remote model providers;
- local model import, parsing, and inference;
- file, camera, clipboard, notification, and biometric access;
- database migrations and backups;
- rendered Markdown, links, and model-generated content;
- release and build automation.

Use least-privilege device permissions, treat model output as untrusted input,
and avoid logging prompts, responses, credentials, or personal data.
