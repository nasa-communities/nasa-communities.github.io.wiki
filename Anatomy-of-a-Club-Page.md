Club pages are created using Markdown files with a specific structure. Each club gets its own file that includes metadata (front matter) and content sections.

## File Structure and Location

1. Create a new `.markdown` file in the appropriate directory (`_clubs/` for published club pages, `_draft_clubs/` for unpublished/in-progress pages)
2. Give the file a brief name using lowercase letters, with hyphens for spaces, including the NASA Center acronym if there's a potential for confusion: `arc-radio.markdown`

## Front Matter (Header Section)

Every club page must start with front matter enclosed by `---`. This contains metadata about the club:

```yaml
---
name: Full Club Name
title: Club Acronym or Short Name
slogan: Pithy slogan!
description: Brief description of the club's purpose 
thumbnail: club_logo.jpg
categories: goddard

contact-email: primary.contact@nasa.gov

socials:
  twitter: https://twitter.com/clubname
  github: https://github.com/clubname
  facebook: https://facebook.com/clubname
  instagram: https://instagram.com/clubname
  youtube: https://youtube.com/clubname
  flickr: https://www.flickr.com/photos/clubname

layout: club
---
```

### Required Fields:
- `name`: The full official name of the club
- `title`: A shorter version or acronym
- `description`: A brief one-sentence description
- `thumbnail`: Logo/image filename (place images in `/assets/images/` directory)
- `contact-email`: Primary contact email
- `layout`: Default is `club` for short/simple club pages; can use `club-with-nav` layout for longer pages that need a navigation sidebar

### Optional Fields:
- `slogan`: Short call to action phrase/slogan that will appear on the club's card on the homepage
- `categories`: The name of the NASA Center hosting the club or community ("ames" for ARC clubs, "goddard" for GSFC clubs, etc.)
- `socials`: Social media links (you can comment out (`#`) or delete any lines that aren't needed)
- `anchors`: Sidebar navigation menu items that link to sections within the page; must specify layout as `club-with-nav`

## Content Sections

After the front matter, add your club's content using Markdown formatting, starting each new section with an H2 heading (`##`).

### Recommended Section Structure:

1. **Introduction Paragraph**: Brief overview of the club
2. **Upcoming Events**: Current and future activities
3. **Membership & Benefits**: How to join, fees, member perks
4. **Past Activities**: Historical events and activities
5. **Officials**: Current leadership and contact information
6. **Additional Sections**: As needed (Newsletters, Bylaws, etc.)

### Section Formatting:

Use this format for each major section:

```markdown
---

## Section Title

Your content here...

### Subsection Title

To break up longer sections as needed.

---
```

### Creating Navigation Anchors:

For sections you want in the navigation menu:

1. Add the anchor to the front matter `anchors` list
2. Use the anchor name as the section heading, with spaces replaced by hyphens and converted to lowercase:

```yaml
anchors:
  - { text: Upcoming Events, anchor: upcoming-events }
```

```markdown
## Upcoming Events
```

## Content Guidelines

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

### Tables:
```markdown
| Role | Details |
|------|---------|
| **President:** | Name<br>Code XXX<br>Email: [email@nasa.gov](mailto:email@nasa.gov) |
```

### Links:
- Internal links: `[Link Text](#section-anchor)`
- External links: `[Link Text](https://example.com)`
- Email links: `[email@nasa.gov](mailto:email@nasa.gov)`

## Images

1. Place image files in `/assets/images/` directory
2. Reference in front matter: `thumbnail: filename.jpg`
3. Embed in content: `![Alt text](/assets/images/filename.jpg)`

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

## Common Issues and Solutions

**Problem**: Navigation links don't work
**Solution**: Ensure anchor names match exactly between front matter and section headings (case-sensitive, use hyphens for spaces). You can check this by going to the "Preview" tab, hovering over a section heading, and seeing where it links (after the `#` in the URL).

**Problem**: Images don't display
**Solution**: Check file path and ensure image exists in `/assets/images/` directory

**Problem**: Front matter errors
**Solution**: Ensure proper YAML syntax with correct indentation and no tabs

## Example Template

Here's a basic template to get started:

```yaml
---
name: Your Club Name
title: YCN
description: Brief description of your club's purpose and activities.
thumbnail: your-logo.jpg
categories: goddard

contact-email: your.contact@nasa.gov

anchors:
  - { text: About, anchor: about }
  - { text: Events, anchor: events }
  - { text: Membership, anchor: membership }
  - { text: Contact, anchor: contact }

layout: club-with-nav
---

Brief introduction about your club...

---

## About

Detailed information about your club's mission and activities...

---

## Events

### Upcoming Events
- List upcoming events here

### Past Events  
- List past events here

---

## Membership

Information about joining the club, fees, benefits...

---

## Contact

**President:** Name<br>
Email: [name@nasa.gov](mailto:name@nasa.gov)
```

This documentation should help users create and maintain club pages effectively. Let me know if you need any clarification or additional sections!