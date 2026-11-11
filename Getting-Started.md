# Getting Started

Five minutes to save your first Prompt and use it in an AI chat.

## 1. Open the extension

Click the My Prompt Manager icon in Chrome's toolbar. The **Library** opens, in the side panel by default.

At the bottom, the **tab bar** takes you to the four Sections: **Library**, **Categories**, **Analytics** and **Settings**.

<p align="center"><img src="images/library-light.png" width="360" alt="The Library"></p>

## 2. Create a Prompt

1. In the Library, click **+ New** at the top. The editor rises from the bottom.
2. **Title** (optional): for example *Code review*. Leave it empty and the extension names the Prompt from the start of its text.
3. **Content**: write the Prompt itself, for example:
   ```
   Review this {{language}} code. Point out bugs, readability issues
   and security problems, most important first.
   ```
   `{{language}}` is a **Variable**: you will fill it in each time you use the Prompt. See [Variables](Managing-Prompts#variables).
4. **Category**: pick one of the chips, or click **+ New category** to create one right there.
5. Click **Save**, or press **⌘S** (Ctrl+S on Windows and Linux).

<p align="center"><img src="images/editor.png" width="360" alt="The New prompt editor, with two Variables"></p>

## 3. Use it in an AI chat

1. Open [claude.ai](https://claude.ai), [chatgpt.com](https://chatgpt.com) or another [supported Platform](Using-Prompts-Across-AI-Platforms#supported-platforms).
2. Open the **Prompt selector** in one of two ways:
   - click the **Prompts** button the extension adds to the chat's input area, or
   - type **`//`** in the input field.
3. Pick your Prompt with the mouse, or with **↑ ↓** and **Enter**.
4. If the Prompt has Variables, fill them in and press **Enter** (*Insert into the chat*).
5. The Prompt is now in the input field. Read it, change it if you want, and send it.

Changed your mind? Click **Undo** in the confirmation shown above the field: what you had typed before comes back.

**Open the Prompt selector** — with the **Prompts** button or `//`:

<img src="images/selector-light.png" width="800" alt="The Prompt selector open on an AI chat">

**Fill in the Variables**, then press Enter:

<img src="images/selector-variables.png" width="640" alt="Filling a Variable">

**The Prompt is in the field**, and Undo is offered right after:

<img src="images/insertion-undo.png" width="640" alt="The Insertion confirmed, with Undo">

🎉 That's it. Every Prompt you insert is counted in [Analytics](Analytics) and listed under **Recent** in the Prompt selector.

## Good habits

- **Name Prompts by their job**: *Email follow-up*, *Code review*, not *Prompt 1*.
- **One job per Prompt**: several small Prompts are easier to find than one big one.
- **Use Variables** for the part that changes each time (`{{topic}}`, `{{audience}}`, `{{language}}`).
- **Pin your favorites** with the star on their card: they stay at the top of the Library.
- **Export a Backup** now and then (**Settings → Your data → Export**): your Library lives only in this browser.

## Next

- [Managing Prompts](Managing-Prompts) — editing, Variables, pinning, sharing, deleting
- [Using Prompts on AI Platforms](Using-Prompts-Across-AI-Platforms) — everything the Prompt selector can do
- [Extension Settings](Extension-Settings) — theme, popup or side panel, sort order
