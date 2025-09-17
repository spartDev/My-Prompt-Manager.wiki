# Managing Prompts

Master the art of creating, organizing, and maintaining your personal prompt library with My Prompt Manager's comprehensive prompt management system.

## Creating Prompts

### The Add Prompt Form

Access the prompt creation form by clicking the **"+ Add Prompt"** button from the main library view.

![Add Prompt Form Interface](https://github.com/user-attachments/assets/7aa23435-38e5-4013-a595-366ca27bb9da)

*Screenshot: Complete add prompt form with all fields visible*

#### Required Fields

**Content** (Up to 10,000 characters)
- The actual text of your prompt
- Supports multi-line text and special characters
- Real-time character counter shows remaining space
- Cannot be empty (validation prevents saving)

#### Optional Fields

**Title** (Up to 100 characters)
- Custom name for easy identification
- If left blank, auto-generated from first 50 characters of content
- Appears prominently on prompt cards
- Helps with search and organization

**Category**
- Dropdown selection of available categories
- Defaults to "Uncategorized" if no other categories exist
- Create new categories via [Category Management](Category-Management.md)
- Affects filtering and visual organization

### Form Validation and Feedback

#### Form Validation
The form provides feedback:

<img width="391" height="571" alt="Screenshot 2025-09-17 at 22 10 27" src="https://github.com/user-attachments/assets/cdf1bbbc-4b69-4604-9890-5d4e43b73370" />

*Screenshot: Form showing validation states for different fields*

- **Character Counters**: Show remaining characters for title and content
- **Error States**: Red borders and error messages for invalid input
- **Success States**: Green indicators when validation passes
- **Save Button**: Disabled until all validation requirements are met

#### Error Messages
- **Empty Content**: "Content is required and cannot be empty"
- **Content Too Long**: "Content must be 10,000 characters or less (currently: X)"
- **Title Too Long**: "Title must be 100 characters or less (currently: X)"

### Advanced Creation Features

#### Auto-Title Generation
When you leave the title field empty:
1. Extension automatically creates a title from your content
2. Uses the first 50 characters, ending at word boundaries
3. Removes excessive whitespace and line breaks
4. Shows preview in the form before saving

#### Duplicate Detection
The extension helps prevent duplicate prompts:

<img width="400" height="800" alt="Duplicate Warning Dialog]" src="https://github.com/user-attachments/assets/e963c561-62dc-4b58-bba9-2fe10b3ec1ee" />

*Screenshot: Warning dialog when similar prompt is detected*

- Uses Levenshtein distance algorithm to find similar content
- Warns when creating prompts very similar to existing ones
- Shows the similar prompt for comparison
- Options to continue anyway or modify your prompt

## Editing Prompts

### Accessing the Edit Form
Edit any prompt by:
- Clicking the **pencil icon** on prompt cards
- Selecting "Edit" from prompt context menus
- Using keyboard navigation with Tab and Enter

![Edit Prompt Interface](https://github.com/user-attachments/assets/e34b8fea-6ec0-4295-bafe-d5eb99c8b0df)

### Edit Form Features

#### Change Detection
The edit form tracks modifications:
- **Save button** remains disabled until changes are detected
- **Visual indicators** show which fields have been modified
- **Unsaved changes warning** when attempting to close with changes

<img width="390" height="142" alt="Change Detection Interface" src="https://github.com/user-attachments/assets/bd3ea62f-93ae-404f-b498-178192e41842" />

*Screenshot: Edit form showing modified fields highlighted*

#### Metadata Display
The edit form shows additional information:
- **Created**: Original creation timestamp
- **Last Modified**: Most recent modification time

#### Save Behavior
- Changes are saved only when explicitly clicking "Save"
- Auto-generated titles are updated if content changes significantly
- Category changes take effect immediately after saving
- Modification timestamp is updated on every save

### Bulk Editing Operations

#### Category Reassignment
When editing categories:
- Prompts automatically update when their category is renamed
- Prompts move to "Uncategorized" when their category is deleted
- Category color changes reflect immediately on all prompt cards

## Organizing Prompts

### Using Categories Effectively

#### Default Organization
- **Uncategorized**: Default category for new prompts
- **Cannot be deleted**: Always available as a fallback
- **Automatically assigned**: When selected category is deleted

#### Custom Categories
Create categories that match your workflow:

**Professional Categories**:
- 📧 Email Templates
- 💼 Meeting Notes
- 📊 Report Writing
- 🔍 Code Reviews

**Creative Categories**:
- ✍️ Story Prompts
- 🎨 Art Descriptions
- 📝 Blog Ideas
- 🎭 Character Development

**Learning Categories**:
- 📚 Study Questions
- 🔬 Research Templates
- 💡 Concept Explanations
- 📖 Summary Frameworks

### Search and Filtering Strategies

#### Effective Search Techniques

<img width="391" height="653" alt="Search Strategies" src="https://github.com/user-attachments/assets/5c938334-d900-48c9-9dc9-8f575b316354" />

*Screenshot: Different search approaches and results*

**Keyword Search**:
- Search across titles, content, and category names
- Use specific terms for precise results
- Multiple keywords narrow down results

**Partial Matching**:
- Search works with partial words and phrases
- Case-insensitive matching
- Highlights matching terms in yellow

**Category Filtering**:
- Click category names to filter by specific categories
- Combine with text search for precise filtering
- Clear filters to return to full library view

#### Search Best Practices
1. **Use distinctive keywords**: Search for unique terms that appear in few prompts
2. **Combine filters**: Use both text search and category filters together
3. **Search by purpose**: Include action words like "review", "template", "checklist"
4. **Tag with keywords**: Include searchable terms in your prompt content

## Deleting Prompts

### Safe Deletion Process

#### Confirmation Dialog
Every prompt deletion requires confirmation:

<img width="400" height="800" alt="Delete Confirmation Dialog" src="https://github.com/user-attachments/assets/6cfb7dbc-e422-42ec-9dad-7f50d67ef068" />

*Screenshot: Confirmation dialog with prompt preview*

- Shows prompt title and content preview
- **"Delete"** button to confirm removal
- **"Cancel"** button to abort operation
- Cannot be undone once confirmed

#### Bulk Operations
Currently, prompts must be deleted individually for safety:
- No bulk delete functionality (prevents accidental data loss)
- Each deletion requires separate confirmation
- Consider exporting before major cleanup operations

## Advanced Prompt Management

### Content Guidelines

#### Character Limits and Best Practices
- **Title**: 100 characters maximum
  - Keep concise and descriptive
  - Use title case for consistency
  - Avoid generic names like "Prompt 1"

- **Content**: 10,000 characters maximum
  - Sufficient for complex prompts and templates
  - Include placeholders for customization (e.g., [TOPIC], [NAME])
  - Use clear formatting with line breaks

#### Prompt Quality Tips
1. **Be Specific**: Clear, actionable prompts work better than vague ones
2. **Include Context**: Provide background information when needed
3. **Use Examples**: Show desired output format or style
4. **Add Placeholders**: Use [BRACKETS] for customizable elements
5. **Version Control**: Update prompts based on results and feedback

### Performance Considerations

#### Storage Management
- **Monitor usage**: Check storage indicator in settings
- **Regular cleanup**: Remove outdated or unused prompts
- **Export backups**: Maintain external copies of important prompts

<img width="352" height="95" alt="Storage Usage Display" src="https://github.com/user-attachments/assets/b1285966-d7ea-4db6-8c1e-a5703f35c622" />

*Screenshot: Storage usage indicator and management options*

#### Large Libraries
For users with many prompts:
- **Effective categorization** becomes more important
- **Descriptive titles** help with quick identification
- **Regular search** is faster than scrolling
- **Export subsets** for different use cases or sharing

### Data Integrity

#### Automatic Safeguards
- **Auto-save**: Changes saved immediately upon form submission
- **Validation**: All input validated before storage
- **Error recovery**: Graceful handling of storage issues
- **Backup prompts**: Extension suggests exports when storage is high

#### Manual Maintenance
- **Regular exports**: Create backups of your prompt library
- **Clean unused categories**: Remove empty or obsolete categories
- **Review and update**: Keep prompts current and relevant
- **Quality control**: Remove or improve low-performing prompts

## Troubleshooting Common Issues

### Prompt Creation Problems

**"Cannot save prompt" Error**
- Check that content field is not empty
- Verify character limits are not exceeded
- Ensure a valid category is selected
- Try refreshing the extension if issues persist

**Duplicate Warning Issues**
- Review the suggested similar prompt
- Modify your content to be more distinctive
- Consider if the existing prompt can be edited instead
- Override warning only if truly different prompts are needed

### Editing Difficulties

**Changes Not Saving**
- Ensure you click "Save" button after making changes
- Check for validation errors preventing save
- Verify that actual changes were made to trigger save button
- Refresh extension if interface appears frozen

**Lost Changes**
- Extension auto-saves on successful form submission
- Closing without saving shows warning dialog
- Browser crashes may cause loss of unsaved changes
- Use frequent saves for long editing sessions

### Organization Challenges

**Too Many Uncategorized Prompts**
- Create specific categories before adding prompts
- Use bulk category reassignment through editing
- Consider workflow-based category structure
- Review and consolidate similar categories

**Difficulty Finding Prompts**
- Improve title consistency and descriptiveness
- Use keyword-rich content for better search results
- Create more specific categories
- Consider tagging important prompts with keywords

---

**Next Steps**: Learn about [Category Management](Category-Management.md) to master prompt organization, or explore [Using Prompts](Using-Prompts.md) to optimize your workflow across AI platforms.