# Privacy & Security

My Prompt Manager is designed to keep your prompts private while providing secure integrations with AI platforms.

## Data Storage

- All prompts, categories, and settings are saved locally using Chrome’s `chrome.storage.local` API.
- No analytics, telemetry, or external network calls are made by the extension.
- Backups exported from the app are standard JSON files—store them securely if they contain sensitive information.

## Permissions

- **Required**: `storage`, `activeTab`, `tabs`, `sidePanel`, and `scripting` support core features like the popup/side panel and prompt insertion.
- **Default host permissions**: `claude.ai`, `chatgpt.com`, and `www.perplexity.ai` are pre-authorised.
- **Optional host permissions**: When you add custom sites, Chrome prompts you to grant access to the new domain. You stay in control—deny the request and the integration will be disabled.

You can review and revoke permissions anytime via `chrome://extensions/` → *My Prompt Manager* → **Site access**.

## Element Picker Safeguards

When configuring custom sites, the element picker includes multiple safety layers:

- Sensitive inputs such as passwords, payment fields, and OTP forms are automatically blocked.
- High-risk domains (banking, government, healthcare, etc.) trigger warnings or require confirmation.
- The picker never extracts field contents—only structural information is stored (CSS selectors, position metadata).
- Attempts are logged in session storage while debug mode is active to aid troubleshooting.

See the in-depth [Element Picker Security](https://github.com/spartDev/My-Prompt-Manager/blob/main/docs/ELEMENT_PICKER_SECURITY.md) document for a technical breakdown.

## Responsible Use

- Treat prompts containing confidential data with care. Use descriptive titles that do not reveal sensitive information.
- Export backups to encrypted storage if they include proprietary or personal material.
- Consider using a separate Chrome profile for work vs. personal libraries when data separation is important.
