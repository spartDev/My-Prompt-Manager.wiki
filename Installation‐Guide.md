# Installation Guide

This guide will help you install My Prompt Manager on your Chrome browser. The extension is available through multiple installation methods.

<img width="171" height="65" alt="Chrome Web Store Badge" src="https://github.com/user-attachments/assets/68755bc8-a2e3-419f-8e9c-c4f52ecb4efb" />

*Install directly from the Chrome Web Store*


## Method 1: Chrome Web Store (Recommended)

### Step 1: Visit the Chrome Web Store
1. Open Google Chrome
2. Visit the [Chrome Web Store listing](https://chromewebstore.google.com/detail/my-prompt-manager/pkolfmhpehacbkphmhnbbfmfoehaikan?hl=en) for My Prompt Manager
3. Click **"Add to Chrome"** button

<img height="450" alt="Chrome Web Store Page" src="https://github.com/user-attachments/assets/496ffcf9-4b35-4815-a54b-30504fff6793" />

*Screenshot: Extension page on Chrome Web Store*

### Step 2: Confirm Installation
1. A popup will appear asking for permission confirmation
2. Click **"Add extension"** to confirm
3. The extension icon will appear in your browser toolbar

<img width="653" height="358" alt="Permission Dialog" src="https://github.com/user-attachments/assets/552d34d9-71e4-4df0-803d-223d5b715183" />

*Screenshot: Chrome permission confirmation dialog*

### Step 3: Verify Installation
1. Look for the My Prompt Manager icon in your browser toolbar
2. If you don't see it, click the puzzle piece icon and pin the extension
3. Click the extension icon to open the popup

<img width="468" height="65" alt="Extension Icon Location" src="https://github.com/user-attachments/assets/850ab147-7a51-4cc2-be40-d3f577e77e7f" />

*Screenshot: Extension icon in Chrome toolbar*

## Method 2: Developer Installation (Advanced Users)

### Prerequisites
- Node.js 18+ installed
- Basic familiarity with command line
- Chrome browser with Developer mode enabled

### Step 1: Download the Source Code
```bash
git clone https://github.com/spartDev/My-Prompt-Manager.git
cd My-Prompt-Manager
```

### Step 2: Build the Extension
```bash
npm install
npm run build
```

### Step 3: Load in Chrome
1. Open Chrome and go to `chrome://extensions/`
2. Enable **"Developer mode"** (toggle in top-right corner)
3. Click **"Load unpacked"**
4. Select the `dist` folder from the project directory

<img alt="Developer Mode Loading" src="https://github.com/user-attachments/assets/2022c615-ac60-44bf-bfd8-004473c12fa0" />

*Screenshot: Loading unpacked extension in developer mode*

## Initial Setup

### First Launch
When you first install the extension:

1. **Click the extension icon** in your toolbar
2. You'll see a welcome screen with the empty prompt library
3. The extension will show **Side Panel mode** by default (Chrome 114+)

<img alt="First Launch Screen" src="https://github.com/user-attachments/assets/8b7a58f8-3b95-4f18-9625-5a415e9f52c9" />

*Screenshot: Extension popup on first launch*

### Choose Your Interface Mode

You can use the extension in two ways:

#### Side Panel Mode (Recommended)
- Keeps the extension open alongside your browsing
- Available in Chrome 114+
- Better for frequent prompt management
- Access via: Extension icon → Settings → Interface Mode


<img width="401" height="442" alt="Side Panel Mode" src="https://github.com/user-attachments/assets/52f25b70-3a7d-47a7-8e74-b1b863817dc1" />

*Screenshot: Extension in side panel mode*

#### Popup Mode
- Classic popup that closes when clicking outside
- Compatible with all Chrome versions
- Better for quick prompt access
- Automatically enabled for older Chrome versions

<img width="401" height="444" alt="Popup Mode" src="https://github.com/user-attachments/assets/58badaf2-dcab-4a37-9af2-e3123cc3b1ab" />

*Screenshot: Extension in popup mode*

## Permissions Explained

My Prompt Manager requests the following permissions:

### Required Permissions (Granted at Installation)
- **Storage**: Save your prompts and settings locally
- **ActiveTab**: Insert prompts into the current webpage
- **Tabs**: Manage side panel and detect page changes
- **SidePanel**: Enable side panel interface (Chrome 114+)

### Optional Permissions (Granted When Needed)
- **Host Permissions**: Access to specific AI platforms:
  - `https://claude.ai/*` - For Claude integration
  - `https://chatgpt.com/*` - For ChatGPT integration
  - `https://www.perplexity.ai/*` - For Perplexity integration
  - Custom sites you add manually

<img width="475" height="226" alt="Permissions Screen" src="https://github.com/user-attachments/assets/8f0d713a-20bb-4292-b962-d5bde710f025" />

*Screenshot: Chrome permissions management*

## Verify Installation is Working

### Test the Popup Interface
1. Click the extension icon in your toolbar
2. You should see the My Prompt Manager interface
3. Try creating a test prompt

### Test Platform Integration
1. Visit [Claude.ai](https://claude.ai) (or any supported platform)
2. Look for the "My Prompts" button near the text input area
3. Click it to open your prompt selector

<img width="898" height="378" alt="Platform Integration Test]" src="https://github.com/user-attachments/assets/a5799954-251e-47af-990d-8b824a2dc41e" />

*Screenshot: My Prompts button on Claude.ai*

## Troubleshooting Installation

### Extension Icon Not Visible
**Problem**: Can't find the extension icon in toolbar
**Solution**:
1. Click the puzzle piece icon (⋯) in Chrome toolbar
2. Find "My Prompt Manager" in the list
3. Click the pin icon to keep it visible

![Pin Extension](https://github.com/user-attachments/assets/fd5fdaa8-ca91-4425-9399-fc2a705cf4e4)

*Screenshot: Pinning extension to toolbar*

### Permission Issues
**Problem**: Extension asks for additional permissions
**Solution**:
- This is normal when visiting new AI platforms
- Click "Allow" to enable prompt insertion on that site
- You can revoke permissions later in Chrome settings

### Extension Not Loading
**Problem**: Extension icon is grayed out or not working
**Solution**:
1. Go to `chrome://extensions/`
2. Find My Prompt Manager
3. Toggle it off and back on
4. Reload any open webpages

### Developer Installation Issues
**Problem**: Build fails or extension won't load
**Solution**:
1. Ensure Node.js 18+ is installed: `node --version`
2. Clear node_modules: `rm -rf node_modules && npm install`
3. Rebuild: `npm run build`
4. Check that `dist` folder was created

## System Requirements

### Minimum Requirements
- **Browser**: Google Chrome 114+ (for full feature support)
- **Operating System**: Windows 10+, macOS 10.15+, or Linux
- **Storage**: 10 MB available space
- **Network**: Internet connection for Chrome Web Store installation

### Compatibility
- **Chrome**: 114+ (recommended), 88+ (basic support)
- **Chromium**: Full support
- **Edge**: Full support (Chromium-based)
- **Brave**: Full support
- **Opera**: Should work (untested)
- **Firefox**: Not supported (uses Manifest V3)

## Next Steps

Now that you have My Prompt Manager installed:

1. **[Get Started](Getting-Started.md)** - Create your first prompts
2. **[Basic Tutorial](Basic-Tutorial.md)** - Learn the essential features
3. **[Extension Settings](Extension-Settings.md)** - Customize the extension

---

**Need help?** Check our [Troubleshooting Guide](Troubleshooting.md) or [FAQ](FAQ.md) for common questions.