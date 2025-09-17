# Extension Settings

Customize My Prompt Manager to fit your workflow with comprehensive settings for appearance, behavior, data management, and platform integration.

## Accessing Settings

### From the Main Interface
1. **Click the gear icon** (⚙️) in the top-right corner of the extension popup or side panel
2. **Settings button** is always visible in the header
3. **Keyboard shortcut**: Tab to settings icon and press Enter

<img width="387" height="85" alt="Settings Access Points" src="https://github.com/user-attachments/assets/b18da9b2-e127-49bb-bb97-d6c1470a3c70" />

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

<img width="378" height="466" alt="Interface Mode Selector" src="https://github.com/user-attachments/assets/b6280344-94bb-4540-aab8-2a35aa3d8d9d" />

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

<img width="388" height="262" alt="Theme Selection Options" src="https://github.com/user-attachments/assets/aa10cb71-8203-4498-a743-88a6b01e9c79" />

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
- **Instant Updates**: Theme changes apply immediately without restart
- **Consistent Experience**: Maintains visual harmony across all interfaces

### Visual Customization Options

#### Typography and Spacing
- **Font Rendering**: Optimized for Chrome's rendering engine
- **Text Scaling**: Respects browser zoom settings
- **Comfortable Spacing**: Designed for easy scanning and interaction

#### Color Scheme Details

<img width="396" height="268" alt="Screenshot 2025-09-17 at 23 21 17" src="https://github.com/user-attachments/assets/4767a162-348d-45a8-891c-6e73e9445cbf" />
<img width="388" height="262" alt="Screenshot 2025-09-17 at 23 18 48" src="https://github.com/user-attachments/assets/fbb78804-a2ee-4aed-afba-dae1350209fa" />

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

<img width="389" height="427" alt="Platform Integration Toggles" src="https://github.com/user-attachments/assets/be529592-1844-4916-b8ec-c35ebdcc5792" />

*Screenshot: Default platform toggle switches*

#### Supported Platforms

**Claude.ai**:
- **Domain**: `claude.ai`
- **Integration**: Native button in message toolbar
- **Status**: Toggle to enable/disable

**ChatGPT**:
- **Domain**: `chatgpt.com`
- **Integration**: Icon in input area toolbar
- **Status**: Toggle to enable/disable

**Perplexity.ai**:
- **Domain**: `www.perplexity.ai`
- **Integration**: Button in ask toolbar
- **Status**: Toggle to enable/disable

#### Platform Toggle Effects
- **Immediate**: Changes take effect immediately on open tabs
- **Memory Efficient**: Disabled platforms don't load integration code
- **Reversible**: Can be toggled on/off without data loss

### Custom Site Management

Add prompt library support to any website with text inputs:

<img width="378" height="297" alt="Custom Site Management Interface" src="https://github.com/user-attachments/assets/0d7d4d90-8fd2-41a6-ab87-b52b9276db31" />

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

<img width="384" height="511" alt="Advanced Custom Site Settings" src="https://github.com/user-attachments/assets/e63d5ea4-a9ea-4220-bd29-4d0e78b5c5be" />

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

### Permission Management

#### Automatic Permission Requests
When adding custom sites:
- **Chrome Prompts**: Browser asks for permission to access new domains
- **User Control**: You can grant or deny permissions
- **Security First**: Extension only requests necessary permissions

<img width="475" height="226" alt="Permission Request Dialog" src="https://github.com/user-attachments/assets/dd1a8c8e-b05b-4b71-b3ff-165c8c9555b3" />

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

<img width="384" height="203" alt="Storage Usage Monitor" src="https://github.com/user-attachments/assets/46d5931b-10e6-4eb7-9797-8d8d42b03092" />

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

<img width="386" height="157" alt="Backup Export Interface" src="https://github.com/user-attachments/assets/5e4fc584-1f52-48f4-b07d-cba51fc7cf7c" />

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

<img width="380" height="157" alt="Data Cleanup Interface" src="https://github.com/user-attachments/assets/44e5dbdd-4ad8-4164-ad59-0272ab985db3" />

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

<img width="386" height="231" alt="Debug Mode Interface" src="https://github.com/user-attachments/assets/1ac2df55-80ff-4a42-9ea3-2155a0ff2d4d" />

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

## Keyboard Shortcuts for Settings

Navigate settings efficiently with keyboard:
- **Tab**: Move between settings sections and options
- **Space**: Toggle switches and checkboxes
- **Enter**: Activate buttons and open dropdowns
- **Escape**: Close settings and return to main interface
- **Arrow Keys**: Navigate dropdown options

---

**Need help?** Check our [Troubleshooting Guide](Troubleshooting.md) or [FAQ](FAQ.md) for common questions.