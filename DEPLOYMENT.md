# GitHub Pages Deployment Guide

This guide will help you deploy your Privacy Policy & Terms of Service website to GitHub Pages.

## Prerequisites

- A GitHub account
- Git installed on your computer
- Basic knowledge of Git commands

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Fill in the repository details:
   - **Repository name**: `privacy-terms` (or your preferred name)
   - **Description**: "Bilingual Privacy Policy & Terms of Service website"
   - **Visibility**: Public (required for free GitHub Pages)
   - **Initialize**: Don't check any boxes (we'll upload existing files)
5. Click "Create repository"

## Step 2: Upload Files to GitHub

### Option A: Using GitHub Web Interface

1. In your new repository, click "uploading an existing file"
2. Drag and drop all files from your local folder:
   - `index.html`
   - `privacy-policy.html`
   - `terms-of-service.html`
   - `styles.css`
   - `README.md`
   - `.gitignore`
   - `_config.yml`
   - `_redirects`
   - `CNAME`
3. Add a commit message: "Initial commit: Add privacy policy and terms of service pages"
4. Click "Commit changes"

### Option B: Using Git Command Line

1. Open terminal/command prompt in your project folder
2. Initialize Git repository:
   ```bash
   git init
   ```
3. Add all files:
   ```bash
   git add .
   ```
4. Commit files:
   ```bash
   git commit -m "Initial commit: Add privacy policy and terms of service pages"
   ```
5. Add remote repository:
   ```bash
   git remote add origin https://github.com/YOURUSERNAME/privacy-terms.git
   ```
6. Push to GitHub:
   ```bash
   git branch -M main
   git push -u origin main
   ```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" section in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"
7. Wait a few minutes for GitHub to build your site

## Step 4: Access Your Website

Your website will be available at:
```
https://YOURUSERNAME.github.io/privacy-terms
```

Replace `YOURUSERNAME` with your actual GitHub username.

## Step 5: Custom Domain (Optional)

If you have a custom domain:

1. Edit the `CNAME` file in your repository
2. Add your domain name (e.g., `yourdomain.com`)
3. Configure your domain's DNS settings:
   - Add a CNAME record pointing to `YOURUSERNAME.github.io`
   - Or add an A record pointing to GitHub's IP addresses
4. Commit the changes

## Updating Your Website

To update your website:

1. Make changes to your local files
2. Commit and push changes:
   ```bash
   git add .
   git commit -m "Update privacy policy content"
   git push origin main
   ```
3. GitHub Pages will automatically rebuild your site

## Troubleshooting

### Site Not Loading
- Wait 5-10 minutes after enabling GitHub Pages
- Check if your repository is public
- Verify the branch and folder settings in Pages settings

### Custom Domain Issues
- Ensure DNS propagation is complete (can take up to 24 hours)
- Check that your CNAME file contains only the domain name
- Verify the domain is not using HTTPS redirects

### Build Errors
- Check the "Actions" tab in your repository for build logs
- Ensure all HTML files are valid
- Verify file paths are correct

## Advanced Configuration

### Jekyll Configuration
The `_config.yml` file contains Jekyll settings for GitHub Pages. You can customize:
- Site title and description
- Author information
- SEO settings
- Plugin configurations

### Redirects
The `_redirects` file handles URL redirects. Add custom redirects as needed.

## Support

If you encounter issues:
1. Check GitHub Pages documentation
2. Review your repository's Actions tab for build errors
3. Ensure all files are properly committed and pushed
4. Verify your repository settings

## Next Steps

After successful deployment:
1. Test all pages and language switching
2. Update contact information in the HTML files
3. Customize the styling in `styles.css`
4. Add your actual business information
5. Consider adding analytics (Google Analytics, etc.)
