# GitHub Pages Domain Configuration Guide

## Current Situation
Your website is currently configured to use the custom domain `kybergang.me`, but you want to use the default GitHub Pages URL: `https://osssik.github.io/aiwebpage/`

## Solution

The custom domain is configured in your GitHub repository settings (not in the code). Follow these steps to remove it:

### Steps to Switch to Default GitHub Pages URL:

1. **Navigate to your repository on GitHub**
   - Go to: https://github.com/osssik/aiwebpage

2. **Access Repository Settings**
   - Click the "Settings" tab in the top menu of your repository

3. **Go to Pages Settings**
   - In the left sidebar, scroll down to "Code and automation" section
   - Click on "Pages"

4. **Remove Custom Domain**
   - In the "Custom domain" section, you'll see a text field with `kybergang.me`
   - Clear this text field (delete `kybergang.me`)
   - Click the "Save" button

5. **Wait for Deployment**
   - GitHub Pages will automatically rebuild your site
   - This usually takes 1-2 minutes
   - Your site will then be available at `https://osssik.github.io/aiwebpage/`

## Verification

After completing the steps above, you can verify the change by:

1. Visiting `https://osssik.github.io/aiwebpage/` in your browser
2. Checking that the "Pages" settings in your repository no longer show a custom domain

## Important Notes

- Your repository code is already correctly configured (no CNAME file exists)
- The custom domain setting is managed by GitHub's infrastructure, not in the code
- Once removed, `kybergang.me` will no longer point to this GitHub Pages site
- You can always re-add a custom domain later if needed

## Need Help?

If you have any issues with these steps, you can:
- Check GitHub's official documentation: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
- Contact GitHub Support
