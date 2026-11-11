# Managing Prompts

Everything about a Prompt: writing it, editing it, using Variables, pinning, copying, sharing and deleting.

## A Prompt card

Each Prompt in the Library is a card showing:

- its **title** — click it to open the Prompt in the editor
- its **Category**, as a colored chip
- the start of its **content**, with your search words highlighted
- its **Variables**, if it has any
- how many times it was **used** (inserted into an AI chat), or *Never used*

and three actions:

| Action | What it does |
|---|---|
| ☆ **Pin to top** | Pins the Prompt: it stays above the others in the Library |
| **Copy** | Copies the content to the clipboard, exactly as saved |
| **Share** | Copies a [Share code](#share-a-prompt) for this Prompt |

<p align="center"><img src="images/card.png" width="436" alt="A pinned Prompt card with a Variable and its use count"></p>

## Create a Prompt

In the Library, click **+ New**. The editor rises from the bottom of the window.

| Field | Rules |
|---|---|
| **Title** | Optional, up to **100 characters**. Left empty, the Prompt is named from the start of its content. |
| **Content** | Required, up to **20,000 characters**. Line breaks and spaces are kept. |
| **Category** | One Category per Prompt. Pick a chip, or click **+ New category** to create one without leaving the editor. |

Save with **Save** or **⌘S** (Ctrl+S). **Esc** closes the editor; if you typed something, it asks before throwing it away.

### Your text is kept exactly as you wrote it

What you save is what gets inserted: the extension never reformats, trims or "cleans" a Prompt's content, not when it shows it, copies it or inserts it.

The one thing it removes, once, when the text comes in, is **hidden characters**: invisible Unicode characters that can change how text is read (control characters, invisible direction marks…). They are often pasted by accident, and nobody can see them. Ordinary characters that happen to be invisible — the joiners inside emoji, the marks Hebrew and Arabic need — are kept.

Text longer than the limits is refused, never cut.

## Variables

A **Variable** is a placeholder written between double braces in the content:

```
Write a {{tone}} email to {{recipient}} about {{topic}}.
```

- The editor highlights Variables as you type, and lists them under the content.
- When you insert the Prompt on an AI site, the Prompt selector asks you for each value, then inserts the filled-in text.
- Copying a Prompt from the Library copies it **with** the `{{…}}` placeholders, as written.

Use simple names (`topic`, `audience`, `language`). The same Variable written twice is asked once.

## Edit a Prompt

Click the Prompt's title on its card. The same editor opens, filled in. **Save** stays off until you change something.

## Pin a Prompt

Click the ☆ on a card. A **Pinned Prompt** appears before the others whatever sort order you chose, and has its own **Pinned** filter in the Library and its own **Pinned** tab in the Prompt selector. Click the star again to unpin it.

## Copy a Prompt

Click **Copy** on the card. The content goes to the clipboard exactly as saved. Copying does not count as a use in Analytics; only an Insertion on an AI site does.

## Share a Prompt

1. Click **Share** on the card. A **Share code** is copied to your clipboard.
2. Send that code to someone (chat, email…).
3. They open the extension, click **+ New**, then **Paste a Share code**, paste it, check the Category and click **Import** (⌘S). The Prompt joins their Library with its title and content. It keeps its Category if they have one with the same name; otherwise it goes to **Uncategorized**, and they can pick another before importing.

A Share code holds one Prompt. To move your whole Library, use a [Backup](Data-Management).

## Delete a Prompt

Open the Prompt in the editor and click **Delete prompt**, then confirm. **This cannot be undone**: export a Backup first if in doubt.

## Limits

| What | Limit |
|---|---|
| Title | 100 characters |
| Content | 20,000 characters |
| Category name | 50 characters |
| Prompts in the Library | 5,000 |
| Space for all Prompts | about 8 MB (see [Data Management](Data-Management#storage)) |

---

**Related**: [Category Management](Category-Management) · [Search and Filtering](Search-and-Filtering) · [Using Prompts on AI Platforms](Using-Prompts-Across-AI-Platforms)
