# Using Prompts on AI Platforms

On an AI chat site, the extension adds a **Prompts** button to the chat's input area. From there — or by typing `//` — you open the **Prompt selector** and insert a Prompt into the input field.

## Supported Platforms

These work out of the box, with no setup:

| Platform | Address |
|---|---|
| Claude | `claude.ai` |
| ChatGPT | `chatgpt.com` |
| Google Gemini | `gemini.google.com` |
| Perplexity | `www.perplexity.ai` |
| Mistral AI (Le Chat) | `chat.mistral.ai` |
| Microsoft Copilot | `copilot.microsoft.com` |
| Microsoft 365 Copilot | `m365.cloud.microsoft` |

Each one can be turned off in **Settings → AI sites**. Any other website can be added as a [custom site](Custom-Site-Setup).

## Open the Prompt selector

Two ways:

- **Click the Prompts button** the extension adds to the chat's input area, with the site's other buttons (attach, voice…).

  <img src="images/platform-icon.png" width="640" alt="The Prompts button in a chat's input area">

  If the site has moved its buttons, the button goes to the bottom-right corner of the input field instead.
- **Type `//`** in the input field. It works at the start of the field or after a space or a line break, so the `//` in `https://` never opens it. The two slashes are removed when the selector opens.

<img src="images/selector-light.png" width="800" alt="The Prompt selector open on an AI chat, light theme">

<img src="images/selector-dark.png" width="800" alt="The Prompt selector, dark theme">

## The Prompt selector

The selector follows the site's light or dark theme. At the top, tabs group your Prompts:

| Tab | Lists |
|---|---|
| **All** | Every Prompt |
| **Pinned** | Your Pinned Prompts |
| **Recent** | The 5 Prompts you inserted most recently, latest first |
| *one per Category* | The Prompts of that Category |

Type to search: the search looks inside the active tab, in titles and content.

### Keyboard

The selector works without a mouse; the shortcuts are shown at its bottom.

| Key | Action |
|---|---|
| **↑ ↓** | Choose a Prompt |
| **← →** | Previous / next tab |
| **Enter** | Insert the chosen Prompt |
| **Esc** | Close the selector (or go back from the Variables form) |
| *typing* | Search |

## Insert a Prompt

1. Choose a Prompt and press **Enter**, or click it.
2. If the Prompt has [Variables](Managing-Prompts#variables), a short form asks for each value. Fill them in and press **Enter** (*Insert into the chat ↵*). **Esc** goes back to the list.
3. The Prompt is written into the input field, **replacing what the field held**, exactly as you saved it (with your Variables filled in).
4. Review it, edit it if you like, and send it yourself: the extension never sends a message for you.

### Undo

Right after an Insertion, a short confirmation appears above the input field, with **Undo**. Click it to put back the text the field held before. (The use still counts in Analytics.)

If an Insertion fails, the confirmation says so, and no use is counted.

## What gets counted

Each Insertion adds one use to the Prompt: it feeds the use count on its card, the **Most Used** filter, the **Recent** tab and [Analytics](Analytics). Copying a Prompt from the Library is not counted.

## If something does not work

- **No Prompts button on the site**: reload the tab; check that the site is on in **Settings → AI sites**.
- **The Prompts button is in the corner of the input field instead of with the other buttons**: the site changed its layout. Everything still works; please [report it](https://github.com/spartDev/My-Prompt-Manager/issues) so the placement can be updated.
- **`//` does not open the selector**: type it at the start of the field or after a space.

More in [Troubleshooting](Troubleshooting#platform-integration).

---

**Related**: [Custom Site Setup](Custom-Site-Setup) · [Managing Prompts](Managing-Prompts) · [Analytics](Analytics)
