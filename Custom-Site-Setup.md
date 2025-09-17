# Custom Site Setup

Learn how to add My Prompt Manager support to any website with text inputs using the powerful custom site configuration system.

## Overview

The Custom Site Setup feature allows you to extend My Prompt Manager beyond the built-in platforms (Claude, ChatGPT, Perplexity) to work with any website that has text input fields.

### What You Can Do
- **Add Any Website**: Support for custom AI platforms, writing tools, or any site with text inputs
- **Interactive Configuration**: Visual element picker for easy setup
- **Flexible Positioning**: Multiple placement options and fine-tuning
- **Security Safeguards**: Automatic protection against sensitive fields
- **Test and Preview**: Real-time testing before saving

### Common Use Cases
- Custom AI platforms (local AI interfaces, company-specific tools)
- Writing platforms (Notion, Google Docs, WordPress admin)
- Development tools (GitHub, GitLab, code editors)
- Communication platforms (Slack, Discord, forums)
- Any website with text input areas

## Getting Started

### Accessing Custom Site Setup

1. **Open Extension Settings**: Click the gear icon (⚙️) in the extension popup/side panel
2. **Navigate to Site Integration**: Select the "Site Integration" section
3. **Find Custom Sites Area**: Scroll to the custom sites management section

<img width="388" height="292" alt="Custom Site Access Path" src="https://github.com/user-attachments/assets/910e762c-6ae9-4522-b11e-bfbbf2412193" />

*Screenshot: Navigation path to custom site setup*

### Quick Setup from Current Tab

The fastest way to add a site:

1. **Navigate to Target Website**: Open the website where you want to add prompt support
2. **Click "Add Current Site"**: Extension automatically detects the current tab
3. **Auto-filled Information**: Site URL and name are populated automatically
4. **One-Click Addition**: Basic configuration applied instantly

<img width="393" height="514" alt="Quick Setup Process" src="https://github.com/user-attachments/assets/5253b190-65d9-4ba9-a938-dc150f3264b8" />

*Screenshot: Quick setup with auto-detection*

## Advanced Configuration with Element Picker

### Understanding the Element Picker

The element picker is an interactive tool that helps you select exactly where the prompt button should appear on your target website.

<img alt="Element Picker Interface" src="https://github.com/user-attachments/assets/4de02cec-e7cf-4322-b4a2-6ce558f4eb46" />

*Screenshot: Element picker in action with visual feedback*

#### Key Features
- **Visual Highlighting**: Elements highlight as you hover over them
- **Security Validation**: Automatically blocks sensitive fields
- **Selector Generation**: Creates stable CSS selectors automatically
- **Real-time Preview**: See exactly where the button will appear

### Using the Element Picker

#### Step-by-Step Process

1. **Activate Picker Mode**:
   - Click "Pick Element" for your custom site
   - Your cursor changes to crosshairs

2. **Navigate and Select**:
   - **Move your mouse** over elements on the target website
   - **Purple highlighting** indicates allowed elements
   - **Red highlighting** shows blocked elements (security protection)
   - **Click to select** the desired element

![Element Selection Process](../docs/screenshots/element-selection-process.gif)
*GIF: Complete element selection workflow*

3. **Review Selection**:
   - **Element Information**: Shows tag name, ID, classes
   - **Generated Selector**: CSS selector that will be used
   - **Placement Options**: Choose button position relative to element

#### Security Features

The element picker includes comprehensive security safeguards:

<img width="443" height="172" alt="Security Features Overview" src="https://github.com/user-attachments/assets/51eb54d2-c3fa-47a6-a32c-d5326729aa3e" />

*Screenshot: Security warning for blocked element*

**Blocked Elements**:
- Password input fields (`input[type="password"]`)
- Credit card and payment forms
- Social Security Number fields
- Banking and financial inputs
- Email and phone verification codes
- Any element with security-related attributes

**Domain-Based Restrictions**:
- Automatically detects banking and financial websites
- Government and healthcare site restrictions
- Corporate security policy compliance
- Additional safeguards for sensitive domains

**Visual Feedback**:
- **Purple Border**: Safe to select
- **Red Border**: Blocked for security
- **Warning Popups**: Explain why elements are blocked

### Positioning Configuration

#### Placement Options

Once you've selected an element, choose how the prompt button relates to it:

<img width="333" height="403" alt="Placement Options" src="https://github.com/user-attachments/assets/2134355d-51bb-4d8d-9840-264bb94afdd4" />

*Screenshot: Different placement positions illustrated*

**Before Element**:
- Button appears to the left of the selected element
- Good for: Toolbar integrations, input prefixes
- CSS: `insertBefore()` DOM operation

**After Element**:
- Button appears to the right of the selected element
- Good for: Input suffixes, action button areas
- Most common choice for text inputs

**Inside at Start**:
- Button appears at the beginning of the element's content
- Good for: Contenteditable areas, rich text editors
- CSS: First child insertion

**Inside at End**:
- Button appears at the end of the element's content
- Good for: Append operations, content areas
- CSS: Last child insertion

#### Offset Fine-Tuning

Adjust the exact positioning with pixel-perfect control:

<img width="334" height="81" alt="Offset Configuration" src="https://github.com/user-attachments/assets/03d7cc5d-1298-4903-b78c-e81bcfc03a33" />

*Screenshot: Offset adjustment controls*

**X-Axis Offset** (-500 to +500 pixels):
- **Negative values**: Move left
- **Positive values**: Move right
- **Common range**: -50 to +50 for fine adjustments

**Y-Axis Offset** (-500 to +500 pixels):
- **Negative values**: Move up
- **Positive values**: Move down
- **Common range**: -20 to +20 for vertical alignment

**Z-Index Control** (1 to 2,147,483,647):
- Controls layering priority
- Higher values appear above other elements
- Default: 1000 (usually sufficient)
- Increase if button appears behind other elements

#### Advanced Positioning Settings

**CSS Selector Customization**:
- **Auto-Generated**: Extension creates optimal selectors
- **Manual Override**: Advanced users can edit selectors directly
- **Validation**: Real-time validation of selector syntax
- **Fallback Options**: Multiple selectors for reliability

**Description Field**:
- **Personal Notes**: Add reminders about configuration choices
- **Troubleshooting Info**: Note any special requirements or quirks

## Best Practices

### Choosing Target Elements

#### Good Element Selection
* ✅ **Stable Elements**: Choose elements that don't change between page loads
* ✅ **Parent Containers**: Select container elements rather than dynamic content
* ✅ **Semantic Elements**: Use elements with clear purpose and structure
* ✅ **Accessible Elements**: Choose elements that work with screen readers

#### Elements to Avoid
* ❌ **Dynamically Generated**: Elements created by JavaScript after page load
* ❌ **Temporary Elements**: Pop-ups, modals, or temporarily visible content
* ❌ **Deeply Nested**: Elements buried deep in complex DOM structures
* ❌ **Frequently Updated**: Elements that change content or attributes often

### Maintenance and Updates

#### Handling Site Updates
When target websites update their design:
1. **Check Existing Configuration**: Test if current setup still works
2. **Update Selectors**: Modify CSS selectors if needed
3. **Retest Positioning**: Verify button placement is still optimal
4. **Document Changes**: Note what changed for future reference

#### Configuration Backup
Before making major changes:
1. **Export Settings**: Backup your custom site configurations
2. **Document Current State**: Screenshot working configurations
3. **Test Thoroughly**: Verify changes work as expected
4. **Rollback Plan**: Keep previous configurations for quick restoration

---

**Need help?** Check our [Troubleshooting Guide](Troubleshooting.md) or [FAQ](FAQ.md) for common questions.