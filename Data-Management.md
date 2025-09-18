# Data Management

Back up your library, restore from previous exports, and keep an eye on Chrome's storage limits. Everything lives in **Settings → Data & Storage**.

## Storage Usage

- A progress bar shows how much of Chrome’s 5 MB `chrome.storage.local` quota you are using.
- Prompt and category counts offer a quick snapshot of library size.
- When usage approaches the limit, export and prune older prompts to stay within the quota.

## Exporting Prompts

1. Open **Settings → Data & Storage**.
2. Click **Export Data**.
3. The extension downloads `prompt-library-backup-YYYY-MM-DD.json`, containing every prompt and category.
4. Store the file somewhere safe (cloud drive, Git repo, encrypted storage, etc.).

Exports are manual—set a reminder if you want regular backups.

## Importing a Backup

1. Click **Import Data** and choose a JSON backup created by the extension.
2. The importer validates the JSON structure. If the file is malformed you’ll see an alert; fix the file and retry.
3. Successful imports **replace** the current library. Export first if you need to merge two collections.

## Clearing Data

- The **Clear Data** button wipes prompts and categories after a double confirmation.
- Always export before clearing to avoid losing work.

## Troubleshooting Tips

- Hitting the storage limit? Remove unused prompts, especially very long ones, or split libraries across multiple Chrome profiles.
- Import failures usually stem from edited JSON. Open the file in a text editor to confirm it is valid, or restore the original export.
- For persistent issues, enable debug mode (Advanced section) and check the browser console for detailed error messages.

Need help recovering from an error? Jump to the [Troubleshooting guide](Troubleshooting#data-importexport-problems).
