This guide will help you format content using **Markdown**, the simple formatting language used in our Jekyll GitHub Pages repository.

Markdown is a lightweight markup language that uses plain text formatting to create structured documents. It's designed to be easy to write and read, allowing you to focus on content while still creating professional-looking pages.

## Text Styles

```

## Headings


# Content Formatting with Markdown

This guide will help you format content using Markdown, the simple formatting language used in our Jekyll GitHub Pages repository.

## Introduction to Markdown

Markdown is a lightweight markup language that uses plain text formatting to create structured documents. It's designed to be easy to write and read, allowing you to focus on content while still creating professional-looking pages.

## Basic Formatting

### Headings

Create headings using hash symbols (`#`). More hash symbols create smaller headings:

```markdown
# Heading 1 (Largest)
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6 (Smallest)
```

### Text Formatting

```markdown
**Bold text** or __Bold text__
*Italic text* or _Italic text_
~~Strikethrough text~~
**Bold and _nested italic_ text**
***All bold and italic text***
```

### Lists

**Unordered Lists** (using asterisks, plus signs, or hyphens):
```markdown
- Item 1
- Item 2
  - Subitem 2.1
  - Subitem 2.2
- Item 3
```

**Ordered Lists**:
```markdown
1. First item
2. Second item
3. Third item
   1. Subitem 3.1
   2. Subitem 3.2
```

### Links

```markdown
[Link text](https://www.example.com)
[Link with title](https://www.example.com "Title appears on hover")
[Link to another page](../other-page)
```

### Images

```markdown
![Alt text for image](https://example.com/image.jpg)
![Alt text for local image](/assets/images/logo.png)
[![Clickable image with link](image.jpg)](https://example.com)
```

### Blockquotes

```markdown
> This is a blockquote
> 
> It can span multiple paragraphs
```

### Horizontal Rule

Create a horizontal line with three or more asterisks, dashes, or underscores:

```markdown
---
***
___
```

### Code

**Inline code** with backticks:
```markdown
Use the `print()` function
```

**Code blocks** with triple backticks:
````markdown
```python
def hello_world():
    print("Hello, world!")
```
````

## Tables in Markdown

### Basic Table Structure

Tables in Markdown use pipes (`|`) to separate columns and hyphens (`-`) to create headers:

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

This renders as:

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |

### Column Alignment

You can align text in columns by using colons in the header row:

```markdown
| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:-------------:|---------------:|
| Text         | Text          | Text           |
| Left         | Center        | Right          |
```

This creates:

| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:-------------:|---------------:|
| Text         | Text          | Text           |
| Left         | Center        | Right          |

### Complex Tables

For more complex tables, use these tips:

- Add a blank line before and after the table
- Escape pipe characters within cells with `\|`
- For line breaks within cells, use HTML `<br>` tags

```markdown
| Name | Role | Contact |
|------|------|---------|
| John Smith | President | Email: john@example.com<br>Phone: 555-1234 |
| Jane Doe | Vice President | Email: jane@example.com<br>Phone: 555-5678 |
```

### Using Table Generators

Creating complex Markdown tables manually can be time-consuming. Use online table generators to make the process easier:

1. **Markdown Tables Generator**: [tablesgenerator.com/markdown_tables](https://www.tablesgenerator.com/markdown_tables)
   - Allows drag-and-drop editing
   - Import from CSV, Excel
   - Generates properly formatted markdown

2. **Tables Generator**: [tables-generator.com](https://www.tables-generator.com/)
   - Multiple format support
   - Visual editor
   - Column/row operations

3. **Markdown Table Editor**: [jbt.github.io/markdown-editor/](https://jbt.github.io/markdown-editor/)
   - Live preview
   - Simple interface
   - Export options

### How to Use a Table Generator:

1. Visit one of the generator sites linked above
2. Enter your data in the grid editor
3. Configure alignment and formatting
4. Click "Generate" to create the markdown code
5. Copy the generated code into your markdown file

## Adding Bootstrap Classes to Tables

Our Jekyll site supports adding Bootstrap classes to tables for enhanced styling. Use the Kramdown syntax for adding classes:

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
{: .table}
```

The `{: .table}` adds Bootstrap's basic table class for better styling. Place it immediately after the table with no blank lines in between.

### Additional Bootstrap Table Classes

You can add multiple Bootstrap classes for different table styles:

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
{: .table .table-striped}
```

Common Bootstrap table classes include:

- `.table` - Basic styling (always include this)
- `.table-striped` - Zebra-striped rows
- `.table-bordered` - Borders on all sides
- `.table-hover` - Hover effect on rows
- `.table-sm` - More compact table
- `.table-responsive` - Horizontal scrolling on small screens

### Example with Multiple Classes

```markdown
| Member | Position | Committee |
|--------|----------|-----------|
| John   | Chair    | Finance   |
| Mary   | Secretary| Events    |
| Robert | Member   | Technology|
{: .table .table-striped .table-hover .table-responsive}
```

### Styling Individual Rows or Cells

For more advanced styling, you can use HTML directly within your markdown:

```markdown
<table class="table table-bordered">
  <thead class="table-dark">
    <tr>
      <th>Name</th>
      <th>Position</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr class="table-success">
      <td>John Smith</td>
      <td>President</td>
      <td>Active</td>
    </tr>
    <tr class="table-warning">
      <td>Jane Doe</td>
      <td>Treasurer</td>
      <td>On Leave</td>
    </tr>
  </tbody>
</table>
```

This creates a table with a dark header, and differently colored rows based on status.

## Other Useful Markdown Features

### Collapsible Sections

Create expandable content sections:

```markdown
<details>
<summary>Click to expand</summary>

This content is hidden until the user clicks to expand.
You can include any markdown formatting here.

- Lists
- **Bold text**
- Even tables!

</details>
```

### Embedding Videos

Embed YouTube videos:

```markdown
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>
```

### Footnotes

Add footnotes to your content:

```markdown
Here is a sentence with a footnote.[^1]

[^1]: This is the footnote content.
```

## Best Practices

1. **Maintain consistent formatting** throughout your document
2. **Preview your changes** before committing them
3. **Use headings hierarchically** - don't skip levels (e.g., go from H1 to H3)
4. **Break up long content** with headings and lists for readability
5. **Test complex formatting** on a small scale before applying to large sections

## Getting Help

If you encounter issues with markdown formatting, try these resources:

- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [CommonMark Specification](https://commonmark.org/)
- [Kramdown Documentation](https://kramdown.gettalong.org/syntax.html) (Jekyll uses this)

## Quick Reference

| Element | Markdown Syntax |
|---------|----------------|
| Heading | `## H2`, `### H3`, `#### H4` |
| Bold | `**bold text**` |
| Italic | `*italicized text*` |
| Link | `[title](https://www.example.com)` |
| Image | `![alt text](https://www.example.com/path/image.jpg)` |
| Ordered List | `1. First item`, `2. Second item` |
| Unordered List | `- First item`, `- Second item` |
| Horizontal Line | `` --- `` |
| Code | `` `code` `` |
| Table | `\| Header \| Header \|`<br>`\|-----\|-----\|`<br>`\| Data \| Data \|`<br>`{: .table}` |

## Content Formatting Examples

### Events Lists:
```markdown
- **Date:** Event Name - Brief description
- **May 1 2024:** Taste of Asian and the Pacific Islands
```

### Contact Information:
```markdown
**President:** Name<br>
Code XXX<br>
Phone: (301)XXX-XXXX<br>
Email: [name@nasa.gov](mailto:name@nasa.gov)
```




## Best Practices

### Content:
- Keep descriptions concise but informative
- Update contact information regularly
- Include recent activities and upcoming events
- Maintain consistent formatting across sections

### Technical:
- Use consistent anchor naming (lowercase, hyphens)
- Test all links before publishing
- Ensure proper Markdown syntax
- Include alt text for images for accessibility

### Navigation:
- Limit anchors to 5-7 main sections
- Use clear, descriptive anchor text
- Order anchors logically (events, membership, past activities, contacts)