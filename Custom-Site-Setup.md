# Custom Site Setup

Use My Prompt Manager on any website that is not a [built-in Platform](Using-Prompts-Across-AI-Platforms#supported-platforms): your company's internal AI tool, a self-hosted chat, another AI service…

Custom sites live in **Settings → AI sites**, after the built-in Platforms. The last row, **Add a custom site**, starts the setup.

<p align="center"><img src="images/settings-ai-sites.png" width="432" alt="Settings, AI sites, with a custom site"></p>

There are two ways to add a site: set it up yourself, or import a configuration someone shared with you.

## Option 1: Manual Configuration

1. Open the website you want to add in a tab.
2. Open the extension → **Settings** → **AI sites** → **Add a custom site** → **Manual Configuration**.
3. Fill in the form:
   - **Website URL** — filled in from your current tab when possible (for example `example.ai`).
   - **Display Name** — optional, the name shown in your list.
   - **Custom Positioning** — optional. Leave it empty and the extension finds the input field itself. Set it only if the icon lands in the wrong place (see below).
4. Click **Add Site**. Chrome asks for permission to access that site: click **Allow**. Without it, the site cannot be added.
5. Reload the site's tab. The extension's icon appears near the input field, and `//` works there too.

### Custom Positioning

If the automatic placement is not right, tell the extension where the icon goes:

1. Click **Pick Element**. Switch to the site's tab: elements light up as you move over them.
2. Click the element the icon should sit next to (a toolbar, the input box…). Press **Esc** to cancel.
3. Choose the **Placement** relative to that element: **Before element**, **After element**, **Inside at start** or **Inside at end**.
4. Optionally nudge it with **Offset X** / **Offset Y** (in pixels), raise **Z-Index** if the icon is hidden behind something, and add a **Description** to remember your choice.

The extension remembers the element by several traits, not only one CSS selector, so the icon usually survives the site's updates.

**Safety**: the picker refuses sensitive fields (passwords, payment and card fields, one-time codes…) and warns on sensitive sites (banking, health, government). It only stores where the element is, never what is typed in it.

## Option 2: Import Configuration

Someone set up a site and shared its **configuration code** with you:

1. **Settings** → **AI sites** → **Add a custom site** → **Import Configuration**.
2. Paste the code and click **Preview Configuration**.
3. Check the site name, address, positioning and any security notes.
4. Click **Import**, and allow access to the site when Chrome asks. The site appears in **AI sites**, turned on.

Codes for a hostname that is already a built-in Platform are refused: that site already works.

## Manage your custom sites

Each custom site has a row in **AI sites**:

- the **switch** turns it on or off;
- the **⋯** menu offers **Export configuration** (copies a code to share with teammates) and **Remove**.

## When the icon does not appear

- Reload the site's tab after adding it.
- Check that the site's switch is on.
- Check that Chrome still allows the extension on that site: `chrome://extensions/` → My Prompt Manager → **Details** → **Site access**.
- The site may have changed: remove it and add it again with **Pick Element**.
- After building the extension from source, **Pick Element** may ask you to reload the extension in `chrome://extensions/`: do so, then try again.

---

**Related**: [Using Prompts on AI Platforms](Using-Prompts-Across-AI-Platforms) · [Privacy & Security](Privacy-&-Security) · [Troubleshooting](Troubleshooting)
