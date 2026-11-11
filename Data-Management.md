# Data Management

Your Library lives **only in this Chrome profile**, on this device. There is no account and no sync: a **Backup** is how you keep a copy, move your Prompts to another computer or profile, or recover after a mistake.

Everything below is in **Settings → Your data**.

<p align="center"><img src="images/settings-your-data.png" width="432" alt="Settings, Your data"></p>

## Storage

**Stored on this device** shows how much of Chrome's storage the extension uses (Chrome gives each extension 10 MB), and how many Prompts and Categories you have.

| Limit | Value |
|---|---|
| Space for all Prompts | about 8 MB (the rest holds the usage history and settings) |
| Number of Prompts | 5,000 |
| One Prompt | 100-character title, 20,000-character content |

That is room for thousands of ordinary Prompts. As storage fills up, the extension warns you; near the limit it refuses new Prompts rather than lose data. To free space, delete Prompts you don't need ([Analytics → Tidy up](Analytics#tidy-up) finds the never-used ones and the duplicates), or clear the usage history in Analytics.

## Export a Backup

1. Click **Export**.
2. Choose where to save the file (Chrome may save it straight to your Downloads folder instead). It is named `prompt-library-backup-YYYY-MM-DD.json`.

The Backup holds all your **Prompts** (with their use counts) and **Categories**. It does not hold your settings, custom sites or usage history.

Exports are manual: make one regularly, and always before **Clear all data**, uninstalling, or switching computers.

## Import a Backup

1. Click **Import** and choose a Backup file (`.json`) made by the extension.
2. The Prompts of the Backup are **added** to your Library:
   - a Prompt that is already in your Library (same Prompt, from an earlier Backup of this Library) is **updated** with the Backup's version;
   - every other Prompt is added;
   - Categories the Prompts need are created if missing.

Your current Prompts are not deleted. To get an exact copy of a Backup, **Clear all data** first, then import.

Every Prompt is checked on the way in, as when you type it: invisible hidden characters are removed, and a Prompt that is too long is **skipped**, never cut. When something is skipped or the import stops (for example when storage is full), a report lists what happened, item by item.

## Clear all data

**Clear all data** deletes everything the extension stores — Prompts, Categories, settings, custom sites and usage history — after a confirmation. **It cannot be undone.** Export a Backup first.

## Moving to a new computer

1. On the old one: **Export**.
2. Copy the file to the new computer.
3. Install the extension there, then **Import**.
4. Set up your custom sites again, or move them with **Export configuration** in their **⋯** menu (see [Custom Site Setup](Custom-Site-Setup#manage-your-custom-sites)).

## Sharing a single Prompt

To give one Prompt to someone, a [Share code](Managing-Prompts#share-a-prompt) is simpler than a Backup.

---

**Related**: [Privacy & Security](Privacy-&-Security) · [Troubleshooting](Troubleshooting#storage-and-data)
