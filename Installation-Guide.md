# Installation Guide

My Prompt Manager runs in Google Chrome and in other Chromium browsers (Edge, Brave). Install it from the Chrome Web Store, or build it from the source code.

<img width="171" height="65" alt="Chrome Web Store Badge" src="https://github.com/user-attachments/assets/68755bc8-a2e3-419f-8e9c-c4f52ecb4efb" />

## Before you start

- **Chrome 116 or later** (check in `chrome://settings/help`)
- See [System Requirements](System-Requirements) for the other browsers

## Method 1: Chrome Web Store (recommended)

1. Open the [My Prompt Manager page on the Chrome Web Store](https://chromewebstore.google.com/detail/my-prompt-manager/pkolfmhpehacbkphmhnbbfmfoehaikan).
2. Click **Add to Chrome**.
3. Chrome lists what the extension may access (see [Permissions](#permissions) below). Click **Add extension**.

<img width="653" height="358" alt="Permission Dialog" src="https://github.com/user-attachments/assets/552d34d9-71e4-4df0-803d-223d5b715183" />

4. **Pin the extension** so its icon stays in the toolbar: click the puzzle piece icon, then the pin next to *My Prompt Manager*.

![Pin Extension](https://github.com/user-attachments/assets/fd5fdaa8-ca91-4425-9399-fc2a705cf4e4)

Updates install on their own: Chrome keeps the extension up to date, and your Library is kept across updates.

## Method 2: Build from source (advanced)

You need **Node.js 22 or later**, **npm** and **Git**.

```bash
git clone https://github.com/spartDev/My-Prompt-Manager.git
cd My-Prompt-Manager
npm ci
npm run build
```

Then load the build in Chrome:

1. Go to `chrome://extensions/`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist` folder of the project.

<img alt="Developer Mode Loading" src="https://github.com/user-attachments/assets/2022c615-ac60-44bf-bfd8-004473c12fa0" />

After pulling new code, run `npm run build` again, then click the reload arrow on the extension's card in `chrome://extensions/`.

> A build from source and the Chrome Web Store version are two different extensions for Chrome: each has its own Library. Move your Prompts between them with a [Backup](Data-Management).

## First launch

Click the extension's icon. It opens in the **side panel** by default: a panel on the right of the window that stays open while you browse and chat. If you prefer a classic popup that closes when you click elsewhere, change **Settings → Appearance → Open in** to **Popup**.

Your Library starts with one Category, **Uncategorized**, and no Prompts. Head to [Getting Started](Getting-Started) to create your first one.

<p align="center"><img src="images/library-empty.png" width="360" alt="The empty Library on first launch"></p>

## Permissions

| Permission | Why |
|---|---|
| **Storage** | Keep your Prompts, Categories and settings on your device |
| **Side panel** | Open the extension in Chrome's side panel |
| **Tabs**, **Active tab**, **Scripting** | Find the current site, and add the Prompts button to it when you ask |
| **Access to the AI Platforms** | Show the Prompts button on `claude.ai`, `chatgpt.com`, `gemini.google.com`, `www.perplexity.ai`, `chat.mistral.ai`, `copilot.microsoft.com` and `m365.cloud.microsoft` |
| **Other sites** (optional) | Asked only when you add a custom site, and only for that site |

Chrome describes the Platform access as *"Read and change your data on…"*. The extension only adds its button and writes the Prompt you pick into the chat's input field; it does not read your conversations. See [Privacy & Security](Privacy-&-Security).

## Check that it works

1. Click the extension's icon: the Library opens.
2. Open [claude.ai](https://claude.ai) or [chatgpt.com](https://chatgpt.com) and look for the **Prompts** button in the chat's input area, next to the other buttons.
3. Click it: the Prompt selector opens.

Nothing there? Reload the AI site's tab once (tabs that were open before the install don't have the extension yet), then see [Troubleshooting](Troubleshooting).

## Uninstall

Right-click the extension's icon → **Remove from Chrome**. This deletes your Library from the browser: [export a Backup](Data-Management#export-a-backup) first if you want to keep it.

---

**Next**: [Getting Started](Getting-Started)
