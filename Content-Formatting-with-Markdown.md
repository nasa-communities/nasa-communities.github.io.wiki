This guide will help you format content using **Markdown**, the simple formatting language used in our Jekyll GitHub Pages repository.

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
![Alt text for local image](/images/logo.png)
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

### Best Practices for Markdown

1. **Maintain consistent formatting** throughout your document
2. **Preview your changes** before committing them
3. **Use headings hierarchically** - don't skip levels (e.g., go from H1 to H3)
4. **Break up long content** with headings and lists for readability
5. **Test complex formatting** on a small scale before applying to large sections

## Tables in Markdown

### Basic Table Structure

Tables in Markdown use pipes (`|`) to separate columns and hyphens (`-`) to create headers:

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

You can align text in columns by using colons in the header row:

```markdown
| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:-------------:|---------------:|
| Text         | Text          | Text           |
| Left         | Center        | Right          |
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

### Styling Options for Tables

Our Jekyll site supports adding [Bootstrap classes to tables](https://getbootstrap.com/docs/4.6/content/tables/) for enhanced styling. Use the Kramdown syntax for adding classes:

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
{: .table}
```

The `{: .table}` adds Bootstrap's basic `table` class for better styling. Place it immediately after the table with no blank lines in between.

You can add multiple Bootstrap classes for different table styles. Common Bootstrap table classes include:

- `.table` - Basic styling (always include this)
- `.table-striped` - Zebra-striped rows
- `.table-bordered` - Borders on all sides
- `.table-hover` - Hover effect on rows
- `.table-sm` - More compact table
- `.table-responsive` - Horizontal scrolling on small screens

**Example with Multiple Classes:**

```markdown
| Member | Position | Committee |
|--------|----------|-----------|
| John   | Chair    | Finance   |
| Mary   | Secretary| Events    |
| Robert | Member   | Technology|
{: .table .table-striped .table-hover .table-responsive}
```

## Using HTML Inside Markdown

Markdown allows you to mix HTML directly into your content. Most HTML tags work seamlessly:

```markdown
This is **markdown** with <span style="color: red;">HTML styling</span>.

<div class="custom-class">
  You can use HTML blocks too.
</div>

Regular markdown continues here.
```

### Supported HTML Elements

**Inline Elements**
- `<span>`, `<a>`, `<strong>`, `<em>`, `<code>`
- `<img>`, `<br>`, `<sup>`, `<sub>`
- Most formatting tags work as expected

**Block Elements**
- `<div>`, `<p>`, `<blockquote>`
- `<table>`, `<tr>`, `<td>`, `<th>`
- `<ul>`, `<ol>`, `<li>`
- `<h1>` through `<h6>`

**Buttons**
```markdown
<a href="/clubs/sailing/reference-book" class="btn btn-primary">Club Reference Book</a>
```
You can use [Bootstrap button styles](https://getbootstrap.com/docs/4.6/components/buttons/) to customize the look and feel of your buttons.

### Key Limitations

1. **Markdown Inside HTML Blocks**
```markdown
<!-- This WON'T work -->
<div>
  **This markdown won't be processed**
</div>

<!-- This WILL work -->
<div markdown="1">
  **This markdown will be processed**
</div>
```

2. **GitHub Pages Restrictions**
- No `<script>` tags referencing `http://` URLs
- `<iframe` and `<embed>` tags may not work as expected
- Limited JavaScript support

3. **Kramdown-Specific Issues**
```markdown
<!-- Problematic: HTML attributes on same line as content -->
<div class="warning">**Bold text** won't work</div>

<!-- Better: Separate lines -->
<div class="warning">

**Bold text** will work

</div>
```

4. **Inline HTML Mixing**
```markdown
<!-- Avoid mixing markdown and HTML syntax -->
<strong>**This is confusing**</strong>

<!-- Use one or the other -->
<strong>This is HTML</strong>
**This is Markdown**
```

### Best Practices for HTML in Markdown

1. **Use HTML for Styling**
```markdown
<p style="color: blue; font-size: 18px;">
Styled paragraph that Markdown can't handle.
</p>
```

2. **HTML Tables for Complex Layouts**

Markdown tables can't handle merged cells and other more complex table formats. Use HTML tables instead:
```html
<table>
  <tr>
    <td rowspan="2">Merged cell</td>
    <td>Cell 1</td>
  </tr>
  <tr>
    <td>Cell 2</td>
  </tr>
</table>
```

3. **Custom Classes and IDs**

This site's theme is based on Bootstrap, so you can browse the [Bootstrap documentation](https://getbootstrap.com/docs/4.6/getting-started/introduction/) and use most of the classes and IDs without any issue:
```html
<div class="alert alert-warning" id="important-notice">
  <strong>Warning:</strong> This is important information.
</div>
```

## Getting Help

If you encounter issues with markdown formatting, try these resources:

- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [CommonMark Specification](https://commonmark.org/)
- [Kramdown Documentation](https://kramdown.gettalong.org/syntax.html) (Jekyll uses this)
- [Bootstrap Documentation](https://getbootstrap.com/docs/4.6/getting-started/introduction/) for additional styling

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
| Table | `\| Header \| Header \|`<br>`\|--------\|--------\|`<br>`\| Data   \| Data   \|`<br>`{: .table}` |
| Button | `<a href="https://www.example.com" class="btn btn-primary">Button Text</a>`

