# Frequently Asked Questions

## General

### What is My Prompt Manager?
A Chrome extension that keeps your library of reusable prompts and inserts them into AI chats — Claude, ChatGPT, Gemini, Perplexity, Mistral AI, Microsoft Copilot, Microsoft 365 Copilot, and any site you add.

### Is it free?
Yes. It is free and open source (MIT license), with no paid features.

### Which browsers does it work in?
Chrome 116 or later. Edge and Brave should work too. Firefox and Safari are not supported. See [System Requirements](System-Requirements).

### Is my data private?
Yes. Everything stays in your Chrome profile, on your device. No account, no server, no telemetry. See [Privacy & Security](Privacy-&-Security).

## Installing

### How do I install it?
From the [Chrome Web Store](https://chromewebstore.google.com/detail/my-prompt-manager/pkolfmhpehacbkphmhnbbfmfoehaikan): **Add to Chrome**, then pin the icon. See the [Installation Guide](Installation-Guide).

### Can I use it in Incognito windows?
Only if you allow it: `chrome://extensions/` → My Prompt Manager → **Details** → **Allow in Incognito**. Your Library is the same as in normal windows.

### Popup or side panel?
The side panel (default) stays open next to the page while you chat; the popup closes when you click elsewhere. Switch in **Settings → Appearance → Open in**.

## Prompts

### How do I create a Prompt?
Library → **+ New** → write it → **Save** (⌘S / Ctrl+S). See [Getting Started](Getting-Started).

### Do I need a title?
No. Without one, the Prompt is named from the start of its content.

### What is a Variable?
A placeholder written `{{name}}` in a Prompt. When you insert the Prompt, the extension asks you for its value. See [Variables](Managing-Prompts#variables).

### Does the extension change my Prompt's text?
No. It is inserted exactly as you saved it. The only thing removed, once, when the text comes in, is invisible "hidden characters" you could not see anyway.

### How many Prompts can I keep?
Up to 5,000, each up to 20,000 characters, within about 8 MB in total. See [Data Management](Data-Management#storage).

### How do I keep my favorite Prompts at hand?
Pin them with the star on their card: they stay at the top of the Library and get their own **Pinned** tab in the Prompt selector.

### Can I undo a deletion?
For a Category, yes: **Undo** in the Notification. For a Prompt, no — keep a [Backup](Data-Management#export-a-backup).

## On AI sites

### Which sites work out of the box?
Claude, ChatGPT, Google Gemini, Perplexity, Mistral AI, Microsoft Copilot and Microsoft 365 Copilot. See [the list with addresses](Using-Prompts-Across-AI-Platforms#supported-platforms).

### How do I insert a Prompt?
Click the **Prompts** button in the chat's input area, or type `//` in the field. Pick a Prompt, press **Enter**. See [Using Prompts on AI Platforms](Using-Prompts-Across-AI-Platforms).

### Does inserting a Prompt send the message?
No. It only fills the input field; you review and send.

### It replaced what I had typed — can I get it back?
Yes: click **Undo** in the confirmation shown above the field right after the Insertion.

### Can I use it on another website?
Yes: add it as a [custom site](Custom-Site-Setup) in **Settings → AI sites → Add a custom site**.

### Can I use it with no mouse?
Yes. `//` opens the Prompt selector; **↑ ↓** choose, **← →** change tab, **Enter** inserts, **Esc** closes.

## Data and sharing

### How do I back up my Prompts?
**Settings → Your data → Export**. See [Data Management](Data-Management).

### Does importing a Backup erase my current Prompts?
No. It adds the Backup's Prompts, and updates the ones already in your Library.

### Are my Prompts synced between my computers?
No. Export on one, import on the other.

### How do I share a Prompt?
Click **Share** on its card: a Share code is copied. The other person pastes it in **+ → Paste a Share code**. See [Share a Prompt](Managing-Prompts#share-a-prompt).

### How do I share a custom site setup?
In **Settings → AI sites**, open the site's **⋯** menu → **Export configuration**. The other person uses **Add a custom site → Import Configuration**.

## Analytics

### What does Analytics count?
Each time you insert a Prompt from an AI site, over the last 30 days. Copying is not counted. It is all computed on your device. See [Analytics](Analytics).

### How do I find Prompts I never use, or duplicates?
**Analytics → Tidy up → Review**.

## Help

### Where do I report a bug or ask for a feature?
On [GitHub Issues](https://github.com/spartDev/My-Prompt-Manager/issues) (use the `enhancement` label for a feature). See [Troubleshooting](Troubleshooting#report-a-problem) for what to include.
