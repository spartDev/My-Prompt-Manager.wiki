# Privacy & Security

My Prompt Manager works entirely on your device. It has no account, no server, and sends nothing anywhere.

## What is stored, and where

Everything is kept in Chrome's local storage for the extension (`chrome.storage.local`), in your Chrome profile:

| Data | Contents |
|---|---|
| **Prompts** | Title, content, Category, pinned or not, dates, use count |
| **Categories** | Name and color |
| **Settings** | Theme, popup or side panel, sort order, AI sites on/off, custom sites |
| **Usage history** | For each Insertion: which Prompt, on which Platform, when — kept 30 days, for [Analytics](Analytics) |

- No analytics or telemetry is sent: the Analytics Section is computed on your device, from your own history.
- The extension makes no network requests. Even its font is bundled with it.
- Nothing is synced between your computers: to move your Library, use a [Backup](Data-Management).
- Uninstalling the extension deletes all of it.

## What the extension does on AI sites

On the Platforms and the custom sites you enable, the extension:

- adds its icon to the chat's input area and listens for `//` in the input field;
- writes the Prompt you choose into the input field, when you choose it;
- watches the page's layout so the icon stays in place.

It does **not** read your conversations, does not read what you type (beyond spotting `//`), and never sends a message for you.

## Permissions

| Permission | Why |
|---|---|
| `storage` | Keep your data on your device |
| `sidePanel` | Open in Chrome's side panel |
| `tabs`, `activeTab`, `scripting` | Know the current site, and add the extension to it |
| Access to the 7 built-in Platforms | Show the icon there (granted at install) |
| Access to other sites (optional) | Asked site by site, only when you add a custom site |

Review or revoke the access at any time: `chrome://extensions/` → My Prompt Manager → **Details** → **Site access**. Turn a site off in **Settings → AI sites** to stop the extension there without touching Chrome's permissions.

## Your Prompts are kept as written

A Prompt's content is stored and inserted exactly as you saved it. When text comes in — typed, pasted, from a Share code or from a Backup — the extension removes invisible "hidden characters" (control characters, invisible direction marks…), which can hide instructions in a Prompt without anyone seeing them. Visible text is never changed.

Share codes and custom-site configuration codes are checked before they are opened: a damaged or tampered code is refused.

## Element picker safeguards

When you set up a custom site with **Pick Element**:

- sensitive fields — passwords, payment and card fields, one-time codes — cannot be picked;
- sensitive sites (banking, health, government…) show a warning;
- only the element's position on the page is stored, never what it contains.

Technical details: [Element Picker Security](https://github.com/spartDev/My-Prompt-Manager/blob/main/docs/ELEMENT_PICKER_SECURITY.md).

## Good practice

- Don't keep secrets (passwords, API keys) in Prompts: anyone using your Chrome profile can read them.
- A Backup file is plain JSON: store it like any document holding your Prompts.
- Use separate Chrome profiles to keep a work Library apart from a personal one.

Full policy: [Privacy Policy](https://github.com/spartDev/My-Prompt-Manager/blob/main/privacy-policy.md).
