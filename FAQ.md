# Frequently Asked Questions

Get quick answers to the most common questions about My Prompt Manager. Can't find what you're looking for? Check our [Troubleshooting Guide](Troubleshooting).

## General Questions

### What is My Prompt Manager?

**My Prompt Manager** is a Chrome extension that helps you store, organize, and quickly insert text prompts into AI chat platforms like Claude, ChatGPT, and Perplexity. It's like having a personal library of your best prompts that you can access with just a few clicks.

**Key Benefits**:
- Save time by reusing effective prompts
- Organize prompts with categories and colors
- Works across multiple AI platforms
- All data stored locally for privacy

### Is My Prompt Manager free?

**Yes!** My Prompt Manager is completely free and open-source. There are no premium features, subscriptions, or hidden costs.

### Which browsers are supported?

**Chrome-based browsers** with Manifest V3 support:
- ✅ **Google Chrome 114+** (recommended)
- ✅ **Microsoft Edge 114+** (full support)
- ✅ **Brave Browser 1.58+** (full support)
- ⚠️ **Opera 100+** (should work, untested)
- ❌ **Firefox** (not supported - uses different extension system)

### Is my data safe and private?

**Absolutely!** Your privacy is our top priority:
- **Local Storage Only**: All data stays on your device
- **No Cloud Sync**: Nothing is sent to external servers
- **No Tracking**: Zero analytics or user tracking
- **Open Source**: Code is publicly available for review
- **Encrypted Storage**: Uses Chrome's secure storage API

## Installation and Setup

### How do I install My Prompt Manager?

**Chrome Web Store** (Recommended):
1. Visit the [Chrome Web Store listing](https://chromewebstore.google.com/detail/my-prompt-manager/pkolfmhpehacbkphmhnbbfmfoehaikan)
2. Click "Add to Chrome"
3. Click "Add extension" when prompted

**From Source Code** (Advanced):
1. Download from [GitHub](https://github.com/spartDev/My-Prompt-Manager)
2. Run `npm install && npm run build`
3. Load the `dist` folder as an unpacked extension

See our detailed [Installation Guide](Installation-Guide) for step-by-step instructions.

### Why doesn't the extension icon appear in my toolbar?

The extension icon might be hidden in Chrome's extension menu:

1. Click the puzzle piece icon (⋯) in your Chrome toolbar
2. Find "My Prompt Manager" in the list
3. Click the pin icon to keep it visible

### Can I use the extension in incognito/private mode?

**Yes**, but you need to enable it manually:

1. Go to `chrome://extensions/`
2. Find My Prompt Manager
3. Click "Details"
4. Toggle "Allow in incognito" to ON

Note: Your prompts and settings will be the same as in regular mode.

## Using Prompts

### How do I create my first prompt?

**Quick Start Process**:
1. Click the My Prompt Manager icon in your toolbar
2. Click the purple "Create First Prompt" button
3. Enter your prompt text in the Content field
4. Optionally add a title and choose a category
5. Click "Save Prompt"

See our [Getting Started Guide](Getting-Started) for a complete walkthrough.

### What's the difference between title and content?

- **Content** (Required): The actual prompt text that gets inserted
- **Title** (Optional): A name to help you find the prompt later

**Example**:
- **Title**: "Code Review Request"
- **Content**: "Please review this code for performance, readability, and best practices..."

If you don't provide a title, one will be automatically generated from your content.

### Can I edit prompts after creating them?

**Yes!** Click the pencil icon (✏️) on any prompt card to edit it. You can modify the title, content, and category at any time.

### How many prompts can I store?

**Chrome Storage Limit**: Up to 5MB of data, which typically holds:
- **1000+ average-length prompts** (50-100 words each)
- **500+ detailed prompts** (200-300 words each)
- **100+ very long prompts** (1000+ words each)

The extension shows a storage usage bar and warns you when approaching limits.

### Can I organize prompts into folders or categories?

**Yes!** Use the category system:
- Create unlimited categories with custom colors
- Filter prompts by category
- Visual organization with color-coded badges
- One category per prompt (like Gmail labels)

Access category management through the "Manage Categories" button in the main interface.

## Platform Integration

### Which AI platforms are supported?

**Built-in Support**:
- ✅ **Claude.ai** - Button in message toolbar
- ✅ **ChatGPT.com** - Icon in input area
- ✅ **Perplexity.ai** - Button in ask toolbar

**Custom Sites**: You can add any website through the extension settings.

### Why don't I see the prompt button on an AI platform?

**Common Solutions**:
1. **Check if enabled**: Settings → Site Integration → Toggle the platform ON
2. **Refresh the page**: The platform page needs to reload after enabling
3. **Grant permissions**: Chrome may ask for permission to access the site
4. **Wait for page load**: Some platforms load content asynchronously

See our [Troubleshooting Guide](Troubleshooting#platform-integration-issues) for detailed solutions.

### How do I use prompts on supported platforms?

**Simple 3-Step Process**:
1. **Find the button**: Look for "My Prompts" or chat bubble icon
2. **Open the selector**: Click the button to see your prompt library
3. **Select a prompt**: Click any prompt to insert it into the chat


### Can I add support for other AI platforms?

**Yes!** Use the Custom Site Setup feature:
1. Go to Settings → Site Integration
2. Click "Add Custom Site"
3. Enter the website URL
4. Use the element picker to configure positioning
5. Test and save

See our [Custom Site Setup](Custom-Site-Setup) guide for detailed instructions.

### Do prompts work the same on all platforms?

**Mostly yes**, but there are some differences:
- **Claude.ai**: Works with rich-text editor (ProseMirror)
- **ChatGPT**: Works with React-based textarea
- **Perplexity**: Works with contenteditable elements
- **Custom Sites**: Depends on the site's input method

The extension handles these differences automatically.

## Data Management

### How do I back up my prompts?

**Easy Export Process**:
1. Open extension settings (gear icon)
2. Go to "Data Management" section
3. Click "Export Data"
4. Save the JSON file somewhere safe

Files are named: `prompt-library-backup-YYYY-MM-DD.json`

### Can I import prompts from another device?

**Yes!** Use the import feature:
1. Export prompts from the original device
2. On the new device, go to Settings → Data Management
3. Click "Import Data"
4. Select your backup JSON file
5. Confirm the import

**Warning**: Importing replaces all existing data. Export your current data first if you want to keep it.

### What happens if I accidentally delete a prompt?

**Unfortunately**, deleted prompts cannot be recovered. The extension asks for confirmation, but once confirmed, the deletion is permanent.

**Prevention Tips**:
- Export your data regularly as backups
- Be careful with the delete button
- Consider editing instead of deleting when unsure

### Can I share prompts with others?

**Indirect sharing** is possible:
1. Export your prompt library
2. Share the JSON file with others
3. They can import it into their extension

**Note**: This replaces their entire library, so they should export their data first.

## Settings and Customization

### What's the difference between Popup and Side Panel mode?

**Popup Mode** (Classic):
- Opens when you click the extension icon
- Closes when you click outside
- Works with all Chrome versions
- Good for quick, occasional access

**Side Panel Mode** (Recommended):
- Stays open alongside your browsing
- Available in Chrome 114+
- Better for frequent prompt management
- More space for organizing prompts

You can switch between modes anytime in Settings → Appearance.

### Can I change the theme?

**Yes!** Three theme options available:
- **System**: Follows your operating system theme (recommended)
- **Light**: Clean, bright interface
- **Dark**: Easy on the eyes for low-light use

Change themes in Settings → Appearance → Theme.

### How do I enable dark mode?

**Automatic**: Set theme to "System" and it follows your OS dark mode setting
**Manual**: Set theme to "Dark" in Settings → Appearance

The extension also automatically matches the theme of AI platforms when possible.

## Troubleshooting

### The extension seems slow or unresponsive

**Common Solutions**:
1. **Restart Chrome**: Close all Chrome windows and restart
2. **Check memory usage**: Close unused tabs to free memory
3. **Clean up prompts**: Large libraries can slow performance
4. **Disable other extensions**: Test for conflicts temporarily

### Prompts aren't inserting into AI platforms

**Quick Fixes**:
1. **Click in the text input** area before opening prompts
2. **Refresh the AI platform page** and try again
3. **Check browser console** for error messages (F12 → Console)
4. **Enable debug mode** for detailed logging

### I'm getting storage quota warnings

**Immediate Actions**:
1. **Export your data** first (backup)
2. **Delete unused prompts** to free space
3. **Remove empty categories**
4. **Break very long prompts** into smaller ones

**Long-term**: Consider exporting subsets of prompts for different projects.

### The extension stopped working after a Chrome update

**Recovery Steps**:
1. **Refresh extension**: Toggle off/on in `chrome://extensions/`
2. **Check Chrome version**: Ensure you have Chrome 114+
3. **Clear cache**: Restart Chrome completely
4. **Reinstall if needed**: Remove and reinstall from Chrome Web Store

## Advanced Features

### What is debug mode and when should I use it?

**Debug mode** enables detailed logging and diagnostic information:

**Enable it when**:
- Troubleshooting issues
- Setting up custom sites
- Reporting bugs
- Getting support

**How to enable**:
- Settings → Advanced → Enable Debug Mode
- Or in browser console: `localStorage.setItem('prompt-library-debug', 'true')`

### Can I use keyboard shortcuts?

**Yes!** Several keyboard shortcuts are available:
- **Escape**: Close prompt selector or dialogs
- **↑/↓ Arrow keys**: Navigate prompt list
- **Enter**: Select highlighted prompt
- **Tab**: Navigate interface elements
- **Typing**: Auto-focus search in prompt selector

### How do I add support for a new website?

Use the **Custom Site Setup** feature:
1. Visit the target website
2. Go to extension Settings → Site Integration
3. Click "Add Custom Site"
4. Use the element picker to select where the button should appear
5. Test positioning and save

The element picker includes security features that prevent selection of sensitive fields.

### What's the element picker security system?

The element picker includes several security safeguards:
- **Blocks sensitive fields**: Password inputs, credit card forms, etc.
- **Domain restrictions**: Automatically blocks financial/banking sites
- **Visual warnings**: Red highlighting for blocked elements
- **Audit logging**: Records security events for review

This prevents accidentally adding prompts to inappropriate form fields.

## Getting Help

### Where can I get more help?

**Documentation**:
- [Installation Guide](Installation-Guide) - Setup instructions
- [Getting Started](Getting-Started) - First-time user guide
- [Troubleshooting](Troubleshooting) - Common problem solutions
- [User Guides](Home) - Complete documentation

**Community Support**:
- [GitHub Issues](https://github.com/spartDev/My-Prompt-Manager/issues) - Bug reports and feature requests

### How do I report a bug?

**Before Reporting**:
1. Check the [Troubleshooting Guide](Troubleshooting)
2. Search [existing issues](https://github.com/spartDev/My-Prompt-Manager/issues)
3. Try reproducing in incognito mode

**When Reporting**:
1. **Clear title**: Describe the problem concisely
2. **Steps to reproduce**: Exact sequence of actions
3. **Expected vs. actual behavior**
4. **System info**: Chrome version, OS, extension version
5. **Console errors**: Any error messages from F12 → Console

### How can I request new features?

**Feature Requests Welcome!**
1. Check if it's already requested in [GitHub Issues](https://github.com/spartDev/My-Prompt-Manager/issues)
2. Create a new issue with "enhancement" label
3. Describe the feature and why it would be useful
4. Include mockups or examples if helpful

### Is there a roadmap for future features?

**Yes!** Follow the project’s [GitHub issues board](https://github.com/spartDev/My-Prompt-Manager/issues) for planned features and improvements.

**Upcoming features may include**:
- Prompt templates with variables
- Advanced keyboard shortcuts
- Enhanced export options
- Prompt sharing capabilities

---

**Still have questions?** Visit our [Troubleshooting Guide](Troubleshooting) for detailed problem-solving, or browse the complete [User Documentation](Home) for comprehensive guides.
