# Extension Settings

Customize My Prompt Manager to fit your workflow with comprehensive settings for appearance, behavior, data management, and platform integration.

## Accessing Settings

### From the Main Interface
1. **Click the gear icon** (⚙️) in the top-right corner of the extension popup or side panel
2. **Settings button** is always visible in the header
3. **Keyboard shortcut**: Tab to settings icon and press Enter

![Settings Access Points](../docs/screenshots/settings-access-points.png)
*Screenshot: Settings icon location in main interface*

### Settings Navigation
The settings interface is organized into logical sections:
- **Appearance**: Theme, interface mode, visual preferences
- **Site Integration**: Platform toggles and custom site management
- **Data Management**: Storage, backup, import/export
- **Advanced**: Debug mode and developer features

## Appearance Settings

### Interface Mode Selection

Choose how you want to interact with the extension:

![Interface Mode Selector](../docs/screenshots/interface-mode-selector.png)
*Screenshot: Interface mode selection with visual previews*

#### Side Panel Mode (Recommended)
- **Chrome 114+ Feature**: Keeps extension open alongside browsing
- **Persistent Access**: Extension stays open while you browse
- **Better for**: Frequent prompt management and heavy usage
- **Multitasking**: Work with prompts while using AI platforms

#### Popup Mode
- **Universal Compatibility**: Works with all Chrome versions
- **Quick Access**: Opens and closes with single clicks
- **Better for**: Occasional prompt usage
- **Space Saving**: Doesn't take up permanent screen space

**Switching Between Modes**:
- Changes take effect immediately
- No extension restart required
- Settings and data remain unchanged

### Theme Management

#### Available Themes
![Theme Selection Options](../docs/screenshots/theme-selection.png)
*Screenshot: Theme options with visual previews*

**System (Recommended)**:
- Automatically follows your operating system theme
- Switches between light/dark based on system preference
- Updates automatically when system theme changes

**Light Theme**:
- Clean, bright interface optimized for daylight use
- High contrast text for excellent readability
- Professional appearance for work environments

**Dark Theme**:
- Easy on the eyes for low-light conditions
- Reduces eye strain during extended use
- Modern, sleek appearance

#### Theme Synchronization
- **Platform Matching**: Extension automatically detects and matches the theme of AI platforms
- **Instant Updates**: Theme changes apply immediately without restart
- **Consistent Experience**: Maintains visual harmony across all interfaces

### Visual Customization Options

#### Typography and Spacing
- **Font Rendering**: Optimized for Chrome's rendering engine
- **Text Scaling**: Respects browser zoom settings
- **Comfortable Spacing**: Designed for easy scanning and interaction

#### Color Scheme Details
![Theme Color Comparison](../docs/screenshots/theme-color-comparison.png)
*Screenshot: Side-by-side comparison of light and dark themes*

**Light Theme Colors**:
- Background: Clean whites and light grays
- Text: High-contrast dark text
- Accents: Blue for actions, green for success, red for warnings

**Dark Theme Colors**:
- Background: Deep grays and blacks
- Text: Light grays and whites
- Accents: Brighter blues, greens, and reds for visibility

## Site Integration Settings

### Default Platform Management

Control which AI platforms show the prompt library integration:

![Platform Integration Toggles](../docs/screenshots/platform-integration-toggles.png)
*Screenshot: Default platform toggle switches*

#### Supported Platforms

**Claude.ai**:
- **Domain**: `claude.ai`
- **Integration**: Native button in message toolbar
- **Status**: Toggle to enable/disable
- **Performance Priority**: 100 (highest)

**ChatGPT**:
- **Domain**: `chatgpt.com`
- **Integration**: Icon in input area toolbar
- **Status**: Toggle to enable/disable
- **Performance Priority**: 90

**Perplexity.ai**:
- **Domain**: `www.perplexity.ai`
- **Integration**: Button in ask toolbar
- **Status**: Toggle to enable/disable
- **Performance Priority**: 80

#### Platform Toggle Effects
- **Immediate**: Changes take effect immediately on open tabs
- **Memory Efficient**: Disabled platforms don't load integration code
- **Reversible**: Can be toggled on/off without data loss

### Custom Site Management

Add prompt library support to any website with text inputs:

![Custom Site Management Interface](../docs/screenshots/custom-site-management.png)
*Screenshot: Custom site management section*

#### Adding Custom Sites

**Quick Add from Current Tab**:
1. **"Add Current Site" Button**: Automatically detects current tab
2. **Auto-fill Information**: Grabs site name and URL
3. **One-click Setup**: Basic configuration applied automatically

**Manual Site Addition**:
1. **Enter Website URL**: Full domain name (e.g., `example.com`)
2. **Display Name**: How the site appears in your settings
3. **Icon Selection**: Optional visual identifier
4. **Enable Toggle**: Activate integration immediately

#### Advanced Custom Site Configuration

![Advanced Custom Site Settings](../docs/screenshots/advanced-custom-site-settings.png)
*Screenshot: Advanced positioning and configuration options*

**Element Picker Tool**:
- **Interactive Selection**: Click elements on target website
- **Security Safeguards**: Automatically blocks sensitive fields
- **Visual Feedback**: Purple highlighting for allowed elements
- **Generated Selectors**: Creates stable CSS selectors automatically

**Positioning Options**:

| Setting | Description | Options |
|---------|-------------|---------|
| **Placement** | Where to position the button | Before, After, Inside-start, Inside-end |
| **X Offset** | Horizontal adjustment | -500 to +500 pixels |
| **Y Offset** | Vertical adjustment | -500 to +500 pixels |
| **Z-Index** | Layering priority | 1 to 2,147,483,647 |
| **Description** | Custom notes | Optional memo field |

**Testing and Preview**:
- **"Test Positioning" Button**: Shows 3-second preview
- **Element Count Display**: Shows how many elements matched
- **Real-time Validation**: Immediate feedback on selector validity

### Permission Management

#### Automatic Permission Requests
When adding custom sites:
- **Chrome Prompts**: Browser asks for permission to access new domains
- **User Control**: You can grant or deny permissions
- **Security First**: Extension only requests necessary permissions

![Permission Request Dialog](../docs/screenshots/permission-request-dialog.png)
*Screenshot: Chrome permission request for custom site*

#### Manual Permission Management
Advanced users can manage permissions directly:
1. **Chrome Extensions Page**: `chrome://extensions/`
2. **Extension Details**: Click "Details" on My Prompt Manager
3. **Site Access Section**: Review and modify permissions
4. **Grant/Revoke**: Add or remove site access as needed

## Data Management Settings

### Storage Usage Monitoring

Keep track of your prompt library size and Chrome's storage limits:

![Storage Usage Monitor](../docs/screenshots/storage-usage-monitor.png)
*Screenshot: Storage usage indicator with breakdown*

#### Storage Information Display
- **Usage Bar**: Visual representation of storage consumption
- **Numerical Display**: Exact MB used vs. total available
- **Item Counts**: Number of prompts and categories
- **Percentage**: Current usage as percentage of limit

#### Storage Limits
- **Chrome Extension Limit**: 5MB for local storage
- **Typical Capacity**: 1000+ average-length prompts
- **Warning Thresholds**:
  - Yellow warning at 80% (4MB)
  - Red alert at 95% (4.75MB)

### Backup and Export System

Protect your prompt library with comprehensive backup capabilities:

![Backup Export Interface](../docs/screenshots/backup-export-interface.png)
*Screenshot: Data export and backup options*

#### Export Functionality
**One-Click Export**:
1. **"Export Data" Button**: Downloads complete backup
2. **Automatic Filename**: `prompt-library-backup-YYYY-MM-DD.json`
3. **Complete Data**: Includes prompts, categories, and metadata
4. **Version Information**: Includes export version for compatibility

**Export File Contents**:
```json
{
  "version": "1.2.0",
  "exportDate": "2024-12-16T10:30:00.000Z",
  "prompts": [
    {
      "id": "uuid-here",
      "title": "Example Prompt",
      "content": "Prompt text...",
      "category": "category-id",
      "createdAt": "2024-12-01T09:15:00.000Z",
      "updatedAt": "2024-12-15T14:30:00.000Z"
    }
  ],
  "categories": [
    {
      "id": "uuid-here",
      "name": "Category Name",
      "color": "#FF5733"
    }
  ]
}
```

#### Import and Restore System

![Import Restore Interface](../docs/screenshots/import-restore-interface.png)
*Screenshot: Data import interface with validation*

**Import Process**:
1. **File Selection**: Choose JSON backup file
2. **Validation**: Automatic format and integrity checking
3. **Preview**: Shows what will be imported
4. **Confirmation**: Final confirmation before import
5. **Completion**: Success notification with import summary

**Import Validation**:
- **Format Verification**: Ensures valid JSON structure
- **Version Compatibility**: Checks for supported backup versions
- **Data Integrity**: Validates all required fields
- **Size Limits**: Prevents imports that exceed storage quota

**Import Options**:
- **Replace All Data**: Complete replacement of existing library
- **Merge Data**: Combines with existing prompts (future feature)
- **Backup First**: Automatic export before import

### Data Cleanup and Maintenance

#### Storage Cleanup Options
When approaching storage limits:

1. **Smart Suggestions**:
   - Identifies largest prompts for potential cleanup
   - Shows duplicate or similar prompts
   - Highlights unused categories

2. **Bulk Operations**:
   - Delete all prompts in specific categories
   - Remove prompts older than specified date
   - Clear all uncategorized prompts

![Data Cleanup Interface](../docs/screenshots/data-cleanup-interface.png)
*Screenshot: Data cleanup suggestions and options*

#### Complete Reset Option
**"Clear All Data" Feature**:
- **Double Confirmation**: Prevents accidental data loss
- **Irreversible Warning**: Clear explanation of consequences
- **Export Reminder**: Suggests backup before clearing
- **Fresh Start**: Completely resets extension to initial state

## Advanced Settings

### Debug Mode

Enable detailed logging and diagnostic features for troubleshooting:

![Debug Mode Interface](../docs/screenshots/debug-mode-interface.png)
*Screenshot: Debug mode toggle and status indicator*

#### Debug Features
**Console Logging**:
- **Detailed Messages**: Comprehensive operation logging
- **Error Tracking**: Stack traces and error context
- **Performance Metrics**: Timing and memory usage information
- **User Actions**: Logs of all user interactions

**Visual Debug Indicators**:
- **Status Notifications**: On-screen debug messages
- **Element Highlighting**: Visual feedback for troubleshooting
- **Performance Overlays**: Real-time performance information

**Debug Console Interface**:
Access advanced debugging through browser console:
```javascript
// Check extension status
window.__promptLibraryDebug?.getInstance();

// Force reinitialization
window.__promptLibraryDebug?.reinitialize();

// Test prompt insertion
window.__promptLibraryDebug?.testInsertion?.('test content');
```

#### When to Enable Debug Mode
- **Troubleshooting Issues**: When extension behavior is unexpected
- **Custom Site Configuration**: Testing element picker and positioning
- **Performance Problems**: Identifying bottlenecks and memory usage
- **Support Requests**: Gathering detailed information for bug reports

### Developer Options

#### Extension Metadata
View technical information about the extension:
- **Version Number**: Current extension version
- **Build Information**: Development build details
- **Chrome Compatibility**: Supported Chrome version ranges
- **Manifest Version**: Extension manifest version (V3)

#### Performance Settings
- **Animation Preferences**: Enable/disable UI animations
- **Cache Management**: Control DOM query caching behavior
- **Update Frequency**: Adjust how often extension checks for changes

### Reset and Recovery Options

#### Settings Reset
**"Reset All Settings" Option**:
- **Preserves Data**: Keeps all prompts and categories
- **Restores Defaults**: Returns all settings to original values
- **Immediate Effect**: Changes apply instantly
- **Reversible**: Can be customized again after reset

#### Complete Extension Reset
**Nuclear Option**:
- **Clear Everything**: Removes all data, settings, and customizations
- **Fresh Installation State**: Returns extension to initial condition
- **Cannot be Undone**: Permanent data loss without backup
- **Export Reminder**: Strong warning to backup data first

![Reset Options Interface](../docs/screenshots/reset-options-interface.png)
*Screenshot: Reset options with appropriate warnings*

## Settings Import/Export

### Settings Portability
- **Settings Only Export**: Export just configuration, not prompts
- **Complete Export**: Both settings and data in one file
- **Selective Import**: Import only settings from backup files
- **Cross-Device Sync**: Manual synchronization between Chrome installations

### Configuration Profiles
- **Work Profile**: Professional settings and site configurations
- **Personal Profile**: Casual use settings and themes
- **Developer Profile**: Debug mode enabled with advanced features

## Keyboard Shortcuts for Settings

Navigate settings efficiently with keyboard:
- **Tab**: Move between settings sections and options
- **Space**: Toggle switches and checkboxes
- **Enter**: Activate buttons and open dropdowns
- **Escape**: Close settings and return to main interface
- **Arrow Keys**: Navigate dropdown options

---

**Next Steps**: Explore [Data Management](Data-Management.md) for detailed backup and restore procedures, or learn about [Custom Site Setup](Custom-Site-Setup.md) to add support for your favorite websites.