# Getting Started with My Prompt Manager

Welcome to My Prompt Manager! This guide will walk you through creating your first prompts and using them effectively across AI platforms.

![Getting Started Hero](../docs/screenshots/getting-started-hero.png)
*Get up and running with My Prompt Manager in just a few minutes*

## Your First 5 Minutes

### Step 1: Open the Extension
Click the My Prompt Manager icon in your Chrome toolbar. You'll see the main interface with an empty prompt library.

<img alt="Empty Library State" src="https://github.com/user-attachments/assets/98998aa8-86b5-4066-8e02-2cfa6aae6886" />

*Screenshot: Fresh installation with no prompts yet*

### Step 2: Create Your First Category
Before adding prompts, let's organize them with categories:

1. Click the **"Manage Categories"** button
3. Enter a name like "Development" or "Writing"
4. Choose a color to help identify it visually
5. Click **"Add"**

<img width="400" alt="Category Creation" src="https://github.com/user-attachments/assets/df7cafc0-14fc-46ac-880d-62d5ea99e44f" />

*Screenshot: Creating your first category*

### Step 3: Add Your First Prompt
Now let's add a useful prompt:

1. Click the **"+ Add Prompt"** button (prominent rounded button at the bottom)
2. **Title** (optional): Enter "Code Review Request" or leave blank for auto-generation
3. **Content** (required): Enter your prompt text, for example:
   ```
   Please review this code and suggest improvements for:
   1. Performance optimization
   2. Code readability
   3. Best practices adherence
   4. Potential bugs or security issues
   ```

4. **Category**: Select the category you just created
5. Click **"Save Prompt"**

<img width="400" height="800" alt="Add Prompt Form" src="https://github.com/user-attachments/assets/4652fa84-9ef7-4c30-acc9-938a1ee9c7b6" />

*Screenshot: Adding your first prompt with the form filled out*

### Step 4: Test Your Prompt
Let's see how it works on an AI platform:

1. Open a new tab and go to [Claude.ai](https://claude.ai) (or [ChatGPT](https://chatgpt.com))
2. Look for the **"My Prompts"** button inside the text input area
3. Click it to open your prompt selector
4. You'll see your newly created prompt
5. Click on it to insert it into the chat input

![Prompt Insertion Demo](https://github.com/user-attachments/assets/c172ef99-23dd-48ee-9977-55baeca165b5)

*GIF: Demonstration of inserting a prompt into Claude.ai*

🎉 **Congratulations!** You've successfully created and used your first prompt.

## Understanding the Interface

### Main Library View
The main screen shows all your prompts in a card layout:

![Library Interface Breakdown](../docs/screenshots/library-interface-breakdown.png)
*Screenshot: Main library interface with numbered callouts*

1. **Header**: Extension title and settings access
2. **Search Bar**: Find prompts instantly by typing
3. **Category Filter**: Filter prompts by category
4. **Prompt Cards**: Your saved prompts with quick actions
5. **Stats**: Shows total prompts and filtered results
6. **Add Button**: Create new prompts

### Prompt Cards Explained
Each prompt is displayed as a card with:

<img width="400" height="83" alt="Prompt Card Anatomy" src="https://github.com/user-attachments/assets/35a8a5f9-9f39-465b-997b-ff2e6a903951" />

*Screenshot: Individual prompt card with features labeled*

- **Title**: Prompt name (generated automatically if not provided)
- **Content Preview**: First few lines of your prompt
- **Category Badge**: Color-coded category indicator
- **Copy Button**: One-click copy to clipboard
- **Edit Button**: Modify the prompt
- **Delete Button**: Remove the prompt (with confirmation)
- **Timestamp**: When it was last modified

## Essential Features Overview

### 1. Search and Filter
Find prompts quickly using the search bar:
- Searches titles, content, and categories
- Results update as you type
- Search terms are highlighted in yellow

<img width="400" height="800" alt="Search Functionality" src="https://github.com/user-attachments/assets/e5766190-701e-4ab5-b4a3-6cb323d58ef7" />

*Screenshot: Search results with highlighted terms*

### 2. Category System
Organize prompts with visual categories:
- **Default Category**: "Uncategorized" (cannot be deleted)
- **Custom Categories**: Create unlimited categories
- **Color Coding**: Visual identification with custom colors
- **Easy Filtering**: Click category names to filter

![Category Management](https://github.com/user-attachments/assets/d5b75c7d-257a-45e8-9b02-f57cf68cfd1c)

*Screenshot: Category management interface*

### 3. Quick Actions
Efficient prompt management:
- **Copy**: Instant clipboard access
- **Edit**: Modify existing prompts
- **Delete**: Remove prompts with confirmation
- **Search**: Real-time filtering

## Platform Integration Basics

### How It Works
My Prompt Manager automatically detects supported AI platforms and adds a **"My Prompts"** button near text input areas.

### Supported Platforms (Out of the Box)
- **Claude.ai**: Button appears in the message toolbar
- **ChatGPT.com**: Icon appears in the input area
- **Perplexity.ai**: Button appears in the ask toolbar

### Using Prompts on Platforms
1. **Find the Button**: Look for "My Prompts" or the chat bubble icon
2. **Open Selector**: Click to see your prompt library
3. **Search**: Use the search box to find specific prompts
4. **Select**: Click any prompt to insert it
5. **Close**: Click outside or press Escape to close

## Best Practices for Beginners

### 1. Start with Categories
Create categories before adding many prompts:
- **Professional**: Work-related prompts
- **Creative**: Writing and brainstorming
- **Learning**: Study and research prompts
- **Personal**: Private or casual prompts

### 2. Write Clear Titles
Good titles help you find prompts quickly:
- ✅ "Email Follow-up Template"
- ✅ "Code Review Checklist"
- ❌ "Template 1"
- ❌ "Test prompt"

### 3. Keep Prompts Focused
Each prompt should have a single, clear purpose:
- ✅ One prompt for code reviews
- ✅ Separate prompt for documentation
- ❌ One giant prompt for everything

### 4. Use the Search Feature
Instead of scrolling through many prompts:
- Type keywords to find prompts instantly
- Use category filters for broad organization
- Search works across titles, content, and categories

## Common First-Time Questions

### "Can I edit prompts after creating them?"
**Yes!** Click the edit button (pencil icon) on any prompt card to modify it.

### "What happens if I don't add a title?"
**Auto-generation**: The extension will create a title from the first 50 characters of your prompt content.

### "How many prompts can I store?"
**Up to Chrome's limit**: Approximately 5MB of storage, which typically holds 1000+ prompts. You'll see a warning when approaching the limit.

### "Can I use prompts on websites other than Claude/ChatGPT?"
**Yes!** You can add custom sites through the settings. See [Custom Site Setup](Custom-Site-Setup.md) for details.

## Quick Tips for New Users

### Keyboard Shortcuts
- **Escape**: Close prompt selector or cancel operations
- **Tab**: Navigate through interface elements
- **Enter**: Save forms or select highlighted prompts

### Time-Saving Features
- **Quick copy**: Single-click to copy any prompt
- **Search as you type**: Results appear instantly
- **Category colors**: Visual organization at a glance

### Data Safety
- **Local storage**: All data stays on your device
- **No cloud sync**: Privacy-focused, no external servers
- **Backup capability**: Export your prompts anytime (see [Data Management](Data-Management.md))

## What's Next?

Now that you've got the basics:

1. **[Managing Prompts](Managing-Prompts.md)** - Learn advanced prompt management
2. **[Category Management](Category-Management.md)** - Master the category system
3. **[Using Prompts](Using-Prompts.md)** - Explore platform-specific features
4. **[Extension Settings](Extension-Settings.md)** - Customize the extension to your needs

### Pro Tips to Explore
- **Duplicate Detection**: The extension warns you about similar prompts
- **Export/Import**: Back up your prompts or share them
- **Debug Mode**: Enable detailed logging if you encounter issues
- **Custom Sites**: Add support for any website with text inputs

---

**Ready to become a prompt management expert?** Continue with our [Basic Tutorial](Basic-Tutorial.md) for hands-on practice, or jump to any specific topic in our complete guide.