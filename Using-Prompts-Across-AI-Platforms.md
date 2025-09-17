# Using Prompts Across AI Platforms

Learn how to effectively use your prompt library across different AI platforms, understand platform-specific features, and master the prompt insertion workflow.

![Platform Integration Overview](../docs/screenshots/platform-integration-overview.png)
*My Prompt Manager seamlessly integrates with popular AI platforms*

## How Platform Integration Works

### Automatic Detection
My Prompt Manager automatically recognizes supported AI platforms and adds native-looking interface elements:

- **Real-time Detection**: Extension activates when you visit supported sites
- **Native Integration**: UI elements match each platform's design system
- **Smart Positioning**: Buttons appear in logical, accessible locations
- **Theme Synchronization**: Automatically matches light/dark themes

### Universal Prompt Selector
All platforms use the same consistent prompt selector interface:

![Prompt Selector Interface](../docs/screenshots/prompt-selector-interface.png)
*Screenshot: Universal prompt selector modal*

## Claude.ai Integration

### Finding the My Prompts Button
On Claude.ai, the "My Prompts" button appears in the message toolbar:

![Claude Integration Location](../docs/screenshots/claude-integration.png)
*Screenshot: My Prompts button location on Claude.ai*

- **Location**: Next to the Research button in the bottom toolbar
- **Appearance**: Native button matching Claude's design system
- **Behavior**: Opens prompt selector modal on click

### Using Prompts in Claude

#### Step-by-Step Process
1. **Navigate to Claude.ai** and start or continue a conversation
2. **Click "My Prompts"** button in the message toolbar
3. **Search or browse** your prompt library in the modal
4. **Select a prompt** by clicking on it
5. **The prompt is inserted** into Claude's message input
6. **Customize if needed** and send the message

![Claude Prompt Insertion Demo](../docs/screenshots/claude-insertion-demo.gif)
*GIF: Complete workflow of inserting a prompt in Claude*

### Claude-Specific Features

#### ProseMirror Editor Support
Claude uses a sophisticated rich-text editor:
- **Smart Insertion**: Respects cursor position and selection
- **Format Preservation**: Maintains line breaks and spacing
- **Undo Support**: Insertion can be undone with Ctrl+Z
- **Multi-line Handling**: Properly handles complex prompts

#### Advanced Integration
- **Focus Management**: Automatically focuses the editor after insertion
- **Placeholder Clearing**: Removes placeholder text when inserting
- **Event Triggering**: Ensures Claude detects the new content
- **Retry Logic**: Handles dynamic loading with automatic retries

## ChatGPT Integration

### Finding the Prompt Button
On ChatGPT, the extension appears as a small icon in the input area:

![ChatGPT Integration Location](../docs/screenshots/chatgpt-integration.png)
*Screenshot: Extension icon location in ChatGPT*

- **Location**: In the input toolbar area
- **Appearance**: Small icon button matching ChatGPT's style
- **Size**: 18px icon for compact integration

### Using Prompts in ChatGPT

#### Step-by-Step Process
1. **Open ChatGPT.com** and navigate to a chat
2. **Look for the prompt icon** in the input area toolbar
3. **Click the icon** to open your prompt library
4. **Select your desired prompt** from the modal
5. **The prompt appears** in the ChatGPT input field
6. **Edit if necessary** and submit

![ChatGPT Prompt Insertion Demo](../docs/screenshots/chatgpt-insertion-demo.gif)
*GIF: Inserting prompts into ChatGPT*

### ChatGPT-Specific Features

#### React Framework Integration
ChatGPT's interface uses React, requiring special handling:
- **Native Event System**: Triggers React's synthetic events properly
- **State Synchronization**: Ensures UI updates correctly
- **Component Compatibility**: Works with ChatGPT's component lifecycle

#### Textarea Optimization
- **Direct Value Setting**: Uses native HTMLTextAreaElement properties
- **Event Dispatching**: Triggers both input and change events
- **Character Counting**: Updates ChatGPT's character counter correctly

## Perplexity.ai Integration

### Finding the My Prompts Button
On Perplexity, the button appears in the ask toolbar:

![Perplexity Integration Location](../docs/screenshots/perplexity-integration.png)
*Screenshot: My Prompts button on Perplexity.ai*

- **Location**: In the grid layout near the ask input
- **Appearance**: Button with "My Prompts" text
- **Design**: Matches Perplexity's design tokens and animations

### Using Prompts in Perplexity

#### Step-by-Step Process
1. **Visit Perplexity.ai** and prepare to ask a question
2. **Click "My Prompts"** in the ask toolbar
3. **Browse your prompt library** in the selector modal
4. **Click your chosen prompt** to insert it
5. **The prompt fills** the contenteditable ask input
6. **Submit your enhanced question** to Perplexity

![Perplexity Prompt Insertion Demo](../docs/screenshots/perplexity-insertion-demo.gif)
*GIF: Using prompts to enhance Perplexity queries*

### Perplexity-Specific Features

#### ContentEditable Handling
Perplexity uses contenteditable elements instead of standard textareas:
- **Selection Management**: Carefully handles text selection and cursor position
- **DOM Manipulation**: Uses text nodes for safe content insertion
- **Event Coordination**: Triggers comprehensive event sequence
- **Timing Sensitive**: Includes delays to accommodate initialization

#### Multi-Strategy Insertion
- **Primary Method**: execCommand with selection replacement
- **Fallback 1**: Direct DOM text node insertion
- **Fallback 2**: Value property assignment
- **Event Coverage**: Comprehensive event triggering (input, change, keyup, compositionend)

## Universal Prompt Selector

### Modal Interface Design

![Prompt Selector Breakdown](../docs/screenshots/prompt-selector-breakdown.png)
*Screenshot: Prompt selector interface with labeled components*

#### Key Components
1. **Header**: Extension branding and close button
2. **Search Bar**: Real-time filtering with auto-focus
3. **Prompt List**: Scrollable list of available prompts
4. **Quick Actions**: Copy and close options
5. **Footer**: Keyboard shortcut hints

#### Search and Navigation
- **Auto-focus**: Search input automatically focused when opened
- **Real-time Filter**: Results update as you type
- **Keyboard Navigation**:
  - ↑/↓ Arrow keys: Navigate prompt list
  - Enter: Select highlighted prompt
  - Escape: Close modal
  - Tab: Navigate interface elements

### Responsive Design

#### Size Adaptation
- **Desktop**: 400px width, up to 500px height
- **Mobile**: Scales down for smaller screens (≤480px)
- **Content Overflow**: Scrollable prompt list for large libraries

#### Theme Integration
- **Automatic Detection**: Matches host platform's theme (light/dark)
- **Consistent Styling**: Maintains visual harmony with platform
- **Color Scheme**: Adapts text and background colors appropriately

## Keyboard Navigation

### Universal Shortcuts
These shortcuts work across all platforms:

| Shortcut | Action |
|----------|--------|
| **Escape** | Close prompt selector |
| **↑/↓ Arrows** | Navigate prompt list |
| **Enter** | Select highlighted prompt |
| **Tab** | Navigate modal elements |
| **Typing** | Auto-focus search and filter |

![Keyboard Navigation Demo](../docs/screenshots/keyboard-navigation-demo.gif)
*GIF: Navigating the prompt selector with keyboard only*

### Accessibility Features
- **Screen Reader Support**: Full ARIA labeling and semantic HTML
- **Focus Management**: Logical tab order and visual focus indicators
- **High Contrast**: Supports system high contrast modes
- **Keyboard-Only Operation**: Complete functionality without mouse

## Troubleshooting Platform Integration

### Common Issues and Solutions

#### Prompt Button Not Appearing

**Symptoms**: Extension icon/button missing on supported platform
**Causes & Solutions**:

1. **Site Not Enabled**
   - Go to extension settings → Site Integration
   - Ensure the platform is toggled ON
   - Refresh the webpage

2. **Extension Permissions**
   - Chrome may ask for permission to access the site
   - Click "Allow" when prompted
   - Manually grant permissions in `chrome://extensions/`

3. **Dynamic Content Loading**
   - Some platforms load content asynchronously
   - Wait a few seconds and refresh the page
   - Check browser console for error messages

![Troubleshooting Checklist](../docs/screenshots/troubleshooting-checklist.png)
*Screenshot: Extension settings showing site enablement options*

#### Prompt Insertion Not Working

**Symptoms**: Modal opens but clicking prompts doesn't insert text
**Causes & Solutions**:

1. **Input Focus Issues**
   - Click in the text input area before opening prompt selector
   - Ensure cursor is positioned where you want text inserted

2. **Platform Updates**
   - AI platforms frequently update their interfaces
   - Try refreshing the page to reload the extension
   - Check for extension updates

3. **Complex Text Formatting**
   - Some prompts with special characters may not insert properly
   - Try simplifying the prompt content
   - Remove any HTML or markdown formatting

#### Performance Issues

**Symptoms**: Slow prompt selector loading or laggy interface
**Solutions**:

1. **Large Prompt Libraries**
   - Use search to filter results quickly
   - Consider organizing prompts into more specific categories
   - Export and remove unused prompts

2. **Browser Memory**
   - Close unused tabs to free memory
   - Restart Chrome if extension becomes unresponsive
   - Check for other extensions causing conflicts

### Platform-Specific Troubleshooting

#### Claude.ai Issues
- **Editor Not Responding**: Wait for page to fully load before using prompts
- **Text Appears Twice**: Refresh page and try again
- **Format Issues**: Claude's rich editor may modify formatting

#### ChatGPT Issues
- **Input Not Updating**: Ensure you're in a chat conversation, not settings
- **Modal Position**: May appear off-screen on very small windows
- **React Conflicts**: Other browser extensions might interfere

#### Perplexity Issues
- **Timing Problems**: Wait longer after page load before inserting prompts
- **ContentEditable Conflicts**: Ensure ask input is focused before insertion
- **Layout Changes**: Perplexity updates may affect button positioning

## Best Practices for Cross-Platform Use

### Prompt Design for Multiple Platforms

#### Universal Prompts
Design prompts that work well across all platforms:
- **Clear Instructions**: Be explicit about desired behavior
- **Platform-Agnostic Language**: Avoid platform-specific references
- **Flexible Format**: Structure that adapts to different interfaces

#### Platform-Specific Optimization
Some prompts work better on specific platforms:
- **Claude**: Benefits from detailed context and nuanced instructions
- **ChatGPT**: Responds well to structured, step-by-step prompts
- **Perplexity**: Works best with research-oriented, query-style prompts

### Workflow Optimization

#### Efficient Usage Patterns
1. **Quick Access**: Keep frequently used prompts in easy-to-find categories
2. **Platform Switching**: Use consistent prompt names across different AI tools
3. **Context Adaptation**: Modify prompts based on platform strengths
4. **Keyboard Efficiency**: Learn keyboard shortcuts for faster selection

#### Library Organization
- **Platform Categories**: Create categories for platform-specific prompts
- **Use Case Categories**: Organize by task type rather than platform
- **Hybrid Approach**: Combine both organizational methods

---

**Next Steps**: Explore [Platform-Specific Guides](Platform-Guides.md) for detailed instructions for each AI platform, or learn about [Custom Site Setup](Custom-Site-Setup.md) to add support for additional websites.