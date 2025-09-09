Club pages are created using Markdown files with a specific structure. Each club gets its own file that includes metadata (front matter) and content sections.

## File Structure and Location

1. Create a new `.markdown` file in the appropriate directory:
*  `_clubs/` for published club pages
*  `_draft_clubs/` for unpublished, in-progress pages

2. Name the file using lowercase letters with hyphens for spaces, ensuring there are no potential conflicts with similar clubs at other centers: 
*  `gcac.markdown` (Goddard Chinese American Association)
*  `aarc.markdown` (Ames Amateur Radio Club)
*  etc.

3. This filename will determine the final URL when published (for pages in the `_clubs/` folder only):
*  [nasa-communities.org/clubs/gcac/](https://nasa-communities.org/clubs/gcac/)
*  [nasa-communities.org/clubs/aarc/](https://nasa-communities.org/clubs/aarc/)
*  etc.

Be careful when editing the existing filename of a club site, as this will result in the URL changing and may break links or bookmarks.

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

layout: club-with-nav

contact-email: primary.contact@nasa.gov
external-site: https://clubsite.org

socials:
  twitter: https://twitter.com/clubname
  github: https://github.com/clubname
  facebook: https://facebook.com/clubname
  instagram: https://instagram.com/clubname
  youtube: https://youtube.com/clubname
  flickr: https://www.flickr.com/photos/clubname

anchors:
  - { text: Section Name, anchor: "#section-anchor" }
  - { text: Another Section, anchor: "#another-section" }
  - { text: External Link, anchor: "https://clubsite.org/page" }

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
- `categories`: The name of the NASA Center hosting the club or community (`ames` for ARC clubs, `goddard` for GSFC clubs, etc.)
- `external-site`: URL of club website if hosted externally
- `socials`: Social media links (you can delete this section or any specific links that aren't needed)
- `anchors`: Sidebar navigation menu items that can link to sections within the page or external URLs (only works with `club-with-nav` layout)

Here's how these fields will appear on the club pages:

**`club` layout:**

![club layout](https://raw.githubusercontent.com/nasa-communities/nasa-communities.github.io/refs/heads/main/images/wiki_club_page.png "club layout")

**`club-with-nav` layout:**

![club-with-nav layout](https://raw.githubusercontent.com/nasa-communities/nasa-communities.github.io/refs/heads/main/images/wiki_club_with_nav.png "club-with-nav")

---

## Content Sections

After the front matter, add your club's content using [Markdown formatting](https://github.com/nasa-communities/nasa-communities.github.io/wiki/Content-Formatting-with-Markdown/), starting each new section with an H2 heading (`##`).

### Recommended Section Structure:

1. **Introduction Paragraph**: Brief overview of the club
2. **Upcoming Events**: Current and future activities
3. **Membership and Benefits**: How to join, fees, member perks
4. **Past Activities**: Historical events and activities
5. **Officials and Contacts**: Current leadership and contact information
6. **Additional Sections**: As needed (Newsletters, Bylaws, etc.)

### Section Formatting:

Use this format for each major section:

```markdown
---

## Section Title (H2)

Your content here...

### Subsection Title (H3)

To break up longer sections as needed.

---
```

### Creating Navigation Anchors:

For sections you want in the navigation menu:

1. Make sure `layout` is set to `club-with-nav` in the front matter
2. Add the anchor to the front matter `anchors` list
3. Use the anchor name as the section heading, with spaces replaced by hyphens and converted to lowercase:

```yaml
anchors:
  - { text: Upcoming Events, anchor: "#upcoming-events" }
```

```markdown
## Upcoming Events
```

---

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

---

## Common Issues and Solutions

**Problem**: Navigation links don't work

> **Solution**: Ensure anchor names match exactly between front matter and section headings (case-sensitive, use hyphens for spaces). You can check this by going to the "Preview" tab, hovering over a section heading, and seeing where it links (after the `#` in the URL).

**Problem**: Images don't display

> **Solution**: Check file path and ensure image exists in `/images/` directory.

**Problem**: Front matter errors

> **Solution**: Ensure proper YAML syntax with correct indentation and no tabs. Any text with colons (`:`) or hashtags (`#`) should be wrapped in quotation marks (`"`) so it's not interpreted as YAML syntax.

## Templates for New Club Pages

### Simple Page (`club` layout)

You can delete any optional lines in the front matter that aren't needed, or add a `#` to the start of the line to comment it out.

```yaml
---
name: Your Club Name
title: YCN
description: Brief description of your club's purpose and activities.
thumbnail: your-logo.jpg
categories: goddard

contact-email: your.contact@nasa.gov
external-site: https://clubsite.org

socials:
  twitter: https://twitter.com/clubname
  github: https://github.com/clubname
  facebook: https://facebook.com/clubname
  instagram: https://instagram.com/clubname
  youtube: https://youtube.com/clubname
  flickr: https://www.flickr.com/photos/clubname

layout: club

---

Brief introduction about your club...

---

## Upcoming Events
- List upcoming events here

### Past Events  
- List past events here

---

## Membership

Information about joining the club, fees, benefits...

---

## Officers and Contacts

**President:** Name<br>
Email: [name@nasa.gov](mailto:name@nasa.gov)

etc.

```

### With Sidebar Navigation (`club-with-nav` layout)

You can delete any optional lines in the front matter that aren't needed, or add a `#` to the start of the line to comment it out.

```yaml
---
name: Your Club Name
title: YCN
description: Brief description of your club's purpose and activities.
thumbnail: your-logo.jpg
categories: goddard

contact-email: your.contact@nasa.gov
external-site: https://clubsite.org

socials:
  twitter: https://twitter.com/clubname
  github: https://github.com/clubname
  facebook: https://facebook.com/clubname
  instagram: https://instagram.com/clubname
  youtube: https://youtube.com/clubname
  flickr: https://www.flickr.com/photos/clubname

layout: club-with-nav

anchors:
  - { text: Upcoming Events, anchor: upcoming-events }
  - { text: Membership and Benefits, anchor: membership-and-benefits }
  - { text: Past Activities, anchor: past-activities }
  - { text: Officers and Contacts, anchor: officers-and-contacts }
  - { text: Resources, anchor: resources }

---

Brief introduction about your club...

---

## Upcoming Events
- List upcoming events here

View [Past Activities](#past-activities) below. 

---

## Membership and Benefits

Information about joining the club, fees, benefits...

---

## Past Activities
- List past events here

---

## Officers and Contacts

**President:** Name<br>
Email: [name@nasa.gov](mailto:name@nasa.gov)

etc.

---

## Resources
- Add links to important club docs and external sites here

```
