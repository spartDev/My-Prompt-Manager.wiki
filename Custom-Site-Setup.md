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

![Element Picker Interface](../docs/screenshots/element-picker-interface.png)
*Screenshot: Element picker in action with visual feedback*

#### Key Features
- **Visual Highlighting**: Elements highlight as you hover over them
- **Security Validation**: Automatically blocks sensitive fields
- **Selector Generation**: Creates stable CSS selectors automatically
- **Real-time Preview**: See exactly where the button will appear

### Using the Element Picker

#### Step-by-Step Process

1. **Activate Picker Mode**:
   - Click "Configure Positioning" for your custom site
   - Choose "Use Element Picker" option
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

![Security Features Overview](../docs/screenshots/security-features-overview.png)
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
- **Audit Logging**: Records all selection attempts

### Positioning Configuration

#### Placement Options

Once you've selected an element, choose how the prompt button relates to it:

![Placement Options Diagram](../docs/screenshots/placement-options-diagram.png)
*Diagram: Different placement positions illustrated*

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

![Offset Configuration](../docs/screenshots/offset-configuration.png)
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

![Advanced Positioning Settings](../docs/screenshots/advanced-positioning-settings.png)
*Screenshot: Advanced configuration options*

**CSS Selector Customization**:
- **Auto-Generated**: Extension creates optimal selectors
- **Manual Override**: Advanced users can edit selectors directly
- **Validation**: Real-time validation of selector syntax
- **Fallback Options**: Multiple selectors for reliability

**Description Field**:
- **Personal Notes**: Add reminders about configuration choices
- **Team Documentation**: Explain setup for team members
- **Troubleshooting Info**: Note any special requirements or quirks

## Testing and Validation

### Live Preview System

Test your configuration before saving:

![Live Preview System](../docs/screenshots/live-preview-system.png)
*Screenshot: Test positioning feature in action*

#### Test Positioning Feature
1. **"Test Positioning" Button**: Temporarily shows button placement
2. **3-Second Preview**: Button appears briefly to show exact position
3. **Element Count**: Shows how many elements matched your selector
4. **Visual Confirmation**: Green highlighting for successful positioning

#### Validation Checks
- **Selector Validity**: Ensures CSS selector syntax is correct
- **Element Existence**: Confirms target elements exist on the page
- **Positioning Logic**: Validates placement and offset combinations
- **Performance Impact**: Checks for potential performance issues

### Common Configuration Issues

#### Element Selection Problems

**Problem**: "Cannot select desired element"
**Solutions**:
- Wait for page to fully load before using element picker
- Try selecting a parent container instead of specific text
- Check if element is inside an iframe (not supported)
- Ensure element is not dynamically generated

**Problem**: "Selected element doesn't stay highlighted"
**Solutions**:
- Element might be recreated by JavaScript
- Try selecting a more stable parent element
- Use a simpler CSS selector path
- Check for single-page app navigation issues

#### Positioning Difficulties

**Problem**: "Button appears in wrong location"
**Solutions**:
- Adjust X/Y offset values incrementally
- Try different placement options (before, after, inside)
- Check if element has CSS transforms that affect positioning
- Increase Z-index if button appears behind other elements

**Problem**: "Button disappears after page interactions"
**Solutions**:
- Target more stable elements in the DOM hierarchy
- Avoid selecting elements that get replaced by JavaScript
- Use mutation observer-compatible selectors
- Test with different page states (logged in/out, different content)

## Best Practices

### Choosing Target Elements

#### Good Element Selection
✅ **Stable Elements**: Choose elements that don't change between page loads
✅ **Parent Containers**: Select container elements rather than dynamic content
✅ **Semantic Elements**: Use elements with clear purpose and structure
✅ **Accessible Elements**: Choose elements that work with screen readers

#### Elements to Avoid
❌ **Dynamically Generated**: Elements created by JavaScript after page load
❌ **Temporary Elements**: Pop-ups, modals, or temporarily visible content
❌ **Deeply Nested**: Elements buried deep in complex DOM structures
❌ **Frequently Updated**: Elements that change content or attributes often

### Selector Strategy

![Selector Strategy Examples](../docs/screenshots/selector-strategy-examples.png)
*Screenshot: Examples of good vs. problematic selectors*

#### Robust Selector Patterns
```css
/* Good: Uses stable attributes */
[data-testid="message-input"]
#main-editor
.comment-input-container

/* Better: Combines multiple attributes */
textarea[name="message"][placeholder*="Type"]
div.editor[contenteditable="true"]

/* Avoid: Fragile selectors */
body > div:nth-child(3) > div > input
.css-1a2b3c4d5e
```

### Performance Considerations

#### Efficient Configuration
- **Simple Selectors**: Use the simplest selector that works reliably
- **Avoid Complex Queries**: Minimize descendant and sibling selectors
- **Test Performance**: Check that button insertion doesn't slow page loading
- **Monitor Resource Usage**: Watch for memory leaks or excessive DOM queries

#### Scalability Planning
- **Multiple Sites**: Consider consistent naming conventions
- **Team Usage**: Document configurations for team members
- **Maintenance**: Plan for updates when target sites change
- **Backup Configurations**: Export settings before major changes

## Common Use Case Examples

### Adding Support for Popular Platforms

#### Notion Integration
![Notion Integration Example](../docs/screenshots/notion-integration-example.png)
*Screenshot: My Prompt Manager integrated with Notion*

**Target Elements**:
- Main content area: `[data-content-editable-root="true"]`
- Page title: `[data-content-editable-leaf="true"]`

**Recommended Placement**: Inside at start
**Common Issues**: Dynamic content loading, rich text formatting

#### Google Docs Integration
**Target Elements**:
- Document area: `.docs-texteventtarget-iframe`
- Comment input: `.docos-input-textarea`

**Note**: Google Docs uses complex iframe structure - may require advanced configuration

#### GitHub Integration
**Target Elements**:
- Issue comments: `textarea[name="comment[body]"]`
- Commit messages: `input[name="commit_message"]`
- Pull request descriptions: `textarea[name="pull_request[body]"]`

**Recommended Placement**: After element
**Benefits**: Great for template comments and standardized messages

### Development and Code Platforms

#### Local AI Interfaces
Many developers run local AI models with web interfaces:

**Common Patterns**:
- Chat inputs: `textarea[placeholder*="message"]`
- Prompt inputs: `input[name="prompt"]`
- System message areas: `textarea[name="system"]`

**Configuration Tips**:
- Use flexible selectors that work across different AI interfaces
- Test with both light and dark themes
- Consider mobile responsiveness

#### Code Review Platforms
**GitLab**:
- Merge request comments: `.js-md-textarea`
- Issue descriptions: `textarea[name="issue[description]"]`

**Bitbucket**:
- Pull request comments: `textarea[name="content"]`
- Commit comments: `.comment-editor textarea`

### Content Management and Writing

#### WordPress Admin
**Target Elements**:
- Post content: `#content.wp-editor-area`
- Comment replies: `textarea[name="comment"]`
- Custom fields: `textarea[name*="acf"]`

#### Slack Web Interface
**Target Elements**:
- Message input: `[data-qa="message_input"]`
- Thread replies: `.ql-editor[contenteditable="true"]`

**Special Considerations**:
- Rich text formatting preservation
- Emoji and mention handling
- Thread context awareness

## Troubleshooting Custom Sites

### Common Setup Issues

#### Permission Problems
**Symptoms**: Chrome asks for additional permissions
**Solution**: Click "Allow" - extension needs access to inject buttons

**Manual Permission Granting**:
1. Go to `chrome://extensions/`
2. Click "Details" on My Prompt Manager
3. Scroll to "Site access" section
4. Add the domain manually

#### Site Detection Failures
**Symptoms**: Button doesn't appear even after setup
**Diagnostic Steps**:
1. Check if site is enabled in settings
2. Refresh the target webpage
3. Verify selector still matches elements
4. Check browser console for errors

![Custom Site Troubleshooting](../docs/screenshots/custom-site-troubleshooting.png)
*Screenshot: Debug information for custom site issues*

### Advanced Debugging

#### Using Debug Mode
Enable detailed logging for custom site issues:
```javascript
// Enable debug logging
localStorage.setItem('prompt-library-debug', 'true');

// Check custom site detection
window.__promptLibraryDebug?.getInstance();
```

#### Console Debugging Commands
```javascript
// Test selector manually
document.querySelectorAll('your-css-selector-here');

// Check element properties
element.style.position;
element.getBoundingClientRect();

// Simulate button insertion
window.__promptLibraryDebug?.testInsertion?.('test content');
```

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

**Next Steps**: Explore [Extension Settings](Extension-Settings.md) for comprehensive configuration options, or check [Troubleshooting](Troubleshooting.md) if you encounter issues with your custom site setup.