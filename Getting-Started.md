If you're new to GitHub and need to edit club pages, this section will walk you through the entire process from creating an account to making your first edit.

## What is GitHub?

GitHub is a web-based platform that stores and manages code and documents (like our club pages). Think of it as a collaborative filing system where multiple people can safely edit the same documents without overwriting each other's work.

### Key Terms:
- **Repository (repo)**: A folder/project containing all the files (in our case, [nasa-communities.github.io](https://github.com/nasa-communities/nasa-communities.github.io))
- **Commit**: Saving your changes with a description of what you changed
- **Pull Request**: Requesting that your changes be reviewed and added to the main site
- **Markdown**: A simple text formatting language (like a simplified version of HTML)

## Step 1: Create a Free GitHub Account

1. **Go to GitHub.com** (you're already here!) and click the green "Sign up" button in the top right

2. **Choose Your Username**
   - Pick a professional username (you may use this for other projects in the future)
   - Consider using your name or existing user handle from other platforms (like LinkedIn) for easy identification
   - Examples: `john-smith-nasa`, `jsmith-gsfc`, `johnsmith-dev` (if setting up as a work account)

3. **Complete Registration**
   - Enter your email address (either work or personal email)
   - Create a strong password and set up two-factor authentication
   - Verify your account through the email GitHub sends
   - Choose the free account option

4. **Set Up Your Profile** (Optional)
   - Add your name and a brief bio
   - Consider adding your NASA affiliation if this account will used for work: "Software Engineer at NASA GSFC"
   - Upload a profile photo if desired

## Step 2: Request Access to the Repository

Once you have a GitHub account, you'll need permission to edit the club pages repository. Send an email to abigail.r.bowman@nasa.gov and karim.a.said@nasa.gov with the following information:
   
   **Email Template:**
   ```
   Subject: Access Request for NASA Communities for [Your Club Name]
   
   Hello admins,
   
   I would like to request edit access to the NASA Communities GitHub Pages repository to help maintain our club's webpage.
   
   My GitHub username: [your username]
   My community: [club name] at [NASA center]
   My role: [President/Secretary/Web Committee Member/etc.]
   My NASA email: [your current or former NASA email if no longer an active employee]
   
   Please let me know if you need any additional information.
   
   Thank you,
   [Your Name]
   ```

## Step 3: Understanding Access Levels

Once granted access, you'll receive the following permissions:

**Write Access (Most Common for Club Members):**
- Can edit files directly
- Can create and modify club pages
- Changes may require review before going live

## Step 4: Your First Edit - Web Interface Method

Once you have access, you can edit files directly through GitHub's web interface (no software installation required):

### Edit an existing club page

1. **Navigate to Your Club's File**
   - Go to the repository homepage
   - Browse to find your club's `.md` file, either in the `_clubs` folder for published pages or the `_draft_clubs` folder if not yet published
   - Click on the filename

2. **Start Editing**
   - Click the pencil icon (✏️) in the top right of the file view
   - Make your changes using [Markdown formatting](https://github.com/nasa-communities/nasa-communities.github.io/wiki/Content-Formatting-with-Markdown)

3. **Preview Your Changes**
   - Click the "Preview" tab to see how your changes will look
   - Switch back to "Edit file" to continue making changes

4. **Save Your Changes**
   - Scroll down to the "Commit changes" section
   - Add a brief description: "Updated upcoming events section"
   - Choose "Commit directly to the main branch" (if you have write access)
   - Click "Commit changes"

### Create a new club page

1. **Navigate to the Club Directory**
   - From the main repository page, click on the `_clubs/` folder
   - Click "Add file" → "Create new file"

2. **Name Your File**
   - Type the filename: `your-club-name.markdown`
   - Use lowercase letters and hyphens instead of spaces
   - Must end with `.markdown` or `.md`

3. **Add Content**
   - [Copy a page template](https://github.com/nasa-communities/nasa-communities.github.io/wiki/Anatomy-of-a-Club-Page#templates-for-new-club-pages) from the documentation
   - Fill in your club's information
   - Use the "Preview" tab to check formatting

4. **Commit the New File**
   - Add description: "Added [Club Name] page"
   - Click "Commit changes"

## What Happens After You Make Changes?

Depending on how the repository is configured:

**Immediate Publishing:**
- Changes appear on the live website within 1-5 minutes
- GitHub automatically rebuilds the site

**Review Process (If Enabled):**
- Your changes may create a "Pull Request" requiring approval
- A repository admin will review and approve your changes
- You'll receive an email notification when changes go live

## Getting Help

**If You Make a Mistake:**
- Don't panic! GitHub keeps a history of all changes
- Repository admins can easily undo any problematic changes
- Every change is tracked with your username and timestamp

### Common Beginner Issues:

1. **"I can't find the edit button"**
   - You may not have write access yet - contact the repository admin
   - Make sure you're signed into GitHub

2. **"My changes aren't showing on the website"**
   - Wait 5-10 minutes for GitHub Pages to rebuild
   - Check if you have any syntax errors in your Markdown by using the "Preview" tab

3. **"I broke the formatting"**
   - Contact the repository admin - they can easily revert your changes
   - Use the "Preview" tab before committing to catch formatting issues

### Additional Links:

📧 **Repository-Specific Help:**
Contact your club's website administrator or the repository owners.

🔗 **GitHub General Help:**
- GitHub's own help documentation: [docs.github.com](https://docs.github.com)
- GitHub's Markdown guide: [guides.github.com/features/mastering-markdown](https://guides.github.com/features/mastering-markdown)

📚 **Learning Resources:**
- "GitHub for Beginners" tutorials on YouTube
- GitHub's interactive tutorial: [lab.github.com](https://lab.github.com)