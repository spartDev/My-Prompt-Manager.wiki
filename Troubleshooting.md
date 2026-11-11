# Troubleshooting

Start with the quick checks; most problems end there.

## Quick checks

1. **Reload the AI site's tab.** Tabs opened before an install or an update don't have the extension yet.
2. **Is the extension on?** `chrome://extensions/` → My Prompt Manager's switch.
3. **Is the site on?** **Settings → AI sites**: its switch must be on.
4. **Does Chrome allow the extension on that site?** `chrome://extensions/` → My Prompt Manager → **Details** → **Site access**.
5. **Is Chrome up to date?** Version 116 or later (`chrome://settings/help`).

## Installation

### I can't find the extension's icon in the toolbar
Click the puzzle piece icon in Chrome's toolbar, then the pin next to *My Prompt Manager*.

### Clicking the icon does nothing
- Try the other display: **Settings → Appearance → Open in** (**Side panel** or **Popup**). If you can't reach Settings, right-click the icon and choose to open the side panel.
- In `chrome://extensions/`, turn the extension off and on again.
- Still stuck? Restart Chrome.

### A build from source fails or won't load
- Check `node --version`: Node.js 22 or later is needed.
- Run `npm ci`, then `npm run build`, and load the `dist` folder.
- After rebuilding, click the reload arrow on the extension's card in `chrome://extensions/`.

## Platform integration

### The Prompts button doesn't appear on an AI site
- Go through the [quick checks](#quick-checks).
- Wait for the page to finish loading: some sites build their input area late.
- Are you on a [supported address](Using-Prompts-Across-AI-Platforms#supported-platforms)? For example Perplexity is `www.perplexity.ai`. Other addresses need a [custom site](Custom-Site-Setup).
- `//` in the input field opens the Prompt selector even if you can't see the button.

### The Prompts button is in the corner of the input field
The site changed the row of buttons the Prompts button usually joins, so the button moved to the input field's bottom-right corner. It works the same. Please [report it](https://github.com/spartDev/My-Prompt-Manager/issues) with the site's name so the placement can be fixed.

### Typing `//` doesn't open the Prompt selector
- `//` opens it only at the start of the field, or after a space or a line break (so the `//` of a web address doesn't).
- The site must be on in **Settings → AI sites**.

### The Prompt isn't inserted, or the confirmation says the Insertion failed
- Click in the chat's input field, then try again.
- Reload the tab: the site may have updated while it was open.
- A failed Insertion is not counted in Analytics. If it keeps failing on one site, [report it](https://github.com/spartDev/My-Prompt-Manager/issues).

### The Prompt replaced what I had typed
That is how an Insertion works. Click **Undo** in the confirmation above the field right away to get your text back.

### A custom site stopped working
The site has probably changed its layout. Open **Settings → AI sites**, remove the site and add it again with **Pick Element**. See [Custom Site Setup](Custom-Site-Setup#when-the-icon-does-not-appear).

## Storage and data

### "Storage is full" or a storage warning
- Delete Prompts you don't need: **Analytics → Tidy up** lists the never-used ones and the duplicates.
- Clear the usage history in Analytics.
- Very long Prompts take the most room.

See the limits in [Data Management](Data-Management#storage).

### An import says "Invalid backup file"
- Pick a `.json` file made by **Settings → Your data → Export**.
- If you edited the file, check that it is still valid JSON (open it in a JSON validator), or go back to the original export.

### Some Prompts were skipped during an import
The import report lists each one with its reason — usually a Prompt longer than the limits (100-character title, 20,000-character content). Prompts are never cut, so shorten them in the file and import again.

### "The Library could not be read"
Settings shows this when Chrome's storage could not be read. Export is turned off so an empty Backup can't be written over a good one. Leave Settings and open it again; if it persists, restart Chrome.

### I deleted something by mistake
- A **Category**: click **Undo** in the Notification right away (Notifications must be on).
- A **Prompt**: a deletion cannot be undone; [import](Data-Management#import-a-backup) your latest Backup to get it back.

## Display

### Wrong theme
**Settings → Appearance → Theme**: **System** follows your computer, or force **Light** or **Dark**. On AI sites, the Prompt selector follows the site's own theme.

### Notifications don't appear
Check **Settings → Notifications → Show notifications**.

## Collect debug information

Before reporting a bug:

1. Turn on **Settings → Advanced → Debug mode**.
2. Reproduce the problem.
3. Open the browser console (right-click → **Inspect** → **Console**) on the AI site, or on the extension (right-click inside the side panel or popup → **Inspect**).
4. Copy the messages, and turn Debug mode off again.

## Report a problem

Open an [issue on GitHub](https://github.com/spartDev/My-Prompt-Manager/issues) with:

- the extension's version (in the **Settings** header) and Chrome's version;
- the site, and what you did, step by step;
- what you expected, and what happened;
- the console messages, and a screenshot if useful.

Never paste a Prompt holding private information.
