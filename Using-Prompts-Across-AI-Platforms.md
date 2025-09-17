# Using Prompts Across AI Platforms

Learn how to effectively use your prompt library across different AI platforms, understand platform-specific features, and master the prompt insertion workflow.

## How Platform Integration Works

### Automatic Detection
My Prompt Manager automatically recognizes supported AI platforms and adds native-looking interface elements:

- **Real-time Detection**: Extension activates when you visit supported sites
- **Native Integration**: UI elements match each platform's design system
- **Smart Positioning**: Buttons appear in logical, accessible locations
- **Theme Synchronization**: Automatically matches light/dark themes

### Universal Prompt Selector
All platforms use the same consistent prompt selector interface:

<img width="421" height="380" alt="Prompt Selector Interface" src="https://github.com/user-attachments/assets/80257352-9a7c-47a9-a96c-028215ea4a67" />

*Screenshot: Universal prompt selector modal*

## Claude.ai Integration

### Finding the My Prompts Button
On Claude.ai, the "My Prompts" button appears in the message toolbar:

<img width="670" height="62" alt="Claude Integration Location" src="https://github.com/user-attachments/assets/3452f4e1-9446-4553-bed2-74ccafb5a84e" />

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

![Claude Prompt Insertion Demo](https://github.com/user-attachments/assets/23a90479-cda1-4640-870f-19fdea711e9a)

*GIF: Complete workflow of inserting a prompt in Claude*

## ChatGPT Integration

### Finding the Prompt Button
On ChatGPT, the extension appears as a small icon in the input area:

<img width="195" height="90" alt="ChatGPT Integration Location" src="https://github.com/user-attachments/assets/241e6a0c-56ad-4bbc-9613-cff8bfcc7ee6" />

*Screenshot: Extension icon location in ChatGPT*

- **Location**: In the input toolbar area
- **Appearance**: Small icon button matching ChatGPT's style

### Using Prompts in ChatGPT

#### Step-by-Step Process
1. **Open ChatGPT.com** and navigate to a chat
2. **Look for the prompt icon** in the input area toolbar
3. **Click the icon** to open your prompt library
4. **Select your desired prompt** from the modal
5. **The prompt appears** in the ChatGPT input field
6. **Edit if necessary** and submit

![ChatGPT Prompt Insertion Demo](https://github.com/user-attachments/assets/81472add-29d9-414e-84da-d4428a9e6de3)

*GIF: Inserting prompts into ChatGPT*

## Perplexity.ai Integration

### Finding the My Prompts Button
On Perplexity, the button appears in the ask toolbar:

<img width="627" height="62" alt="Perplexity Integration Location]" src="https://github.com/user-attachments/assets/220846b5-3e9f-432e-bd2d-25bf4fc07cd5" />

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

![Perplexity Prompt Insertion Demo](https://github.com/user-attachments/assets/f0c610b5-7dbf-4f0d-b4da-ec39c3463ff1)

*GIF: Using prompts to enhance Perplexity queries*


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

## Best Practices for Cross-Platform Use

### Prompt Design for Multiple Platforms

#### Universal Prompts
Design prompts that work well across all platforms:
- **Clear Instructions**: Be explicit about desired behavior
- **Platform-Agnostic Language**: Avoid platform-specific references
- **Flexible Format**: Structure that adapts to different interfaces

### Workflow Optimization

#### Library Organization
- **Platform Categories**: Create categories for platform-specific prompts
- **Use Case Categories**: Organize by task type rather than platform
- **Hybrid Approach**: Combine both organizational methods

---

**Need help?** Check our [Troubleshooting Guide](Troubleshooting.md) or [FAQ](FAQ.md) for common questions.