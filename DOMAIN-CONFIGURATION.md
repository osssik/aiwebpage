# GitHub Pages Domain Configuration Guide

## Current Situation
Your website is currently configured to use the custom domain `kybergang.me`, but you want to use the default GitHub Pages URL: `https://osssik.github.io/aiwebpage/`

## Solution

The custom domain `kybergang.me` appears in your GitHub Pages settings. Here's how to remove it:

### Method 1: Clear the Custom Domain Field

1. **Navigate to your repository on GitHub**
   - Go to: https://github.com/osssik/aiwebpage

2. **Access Repository Settings**
   - Click the "Settings" tab in the top menu of your repository

3. **Go to Pages Settings**
   - In the left sidebar, scroll down to "Code and automation" section
   - Click on "Pages"

4. **Remove Custom Domain**
   - Look for the "Custom domain" section
   - If there's a text field with `kybergang.me`, delete it completely
   - If the field appears empty but shows kybergang.me elsewhere on the page:
     - Click in the text field
     - Press `Ctrl+A` (or `Cmd+A` on Mac) to select all
     - Press `Delete` or `Backspace` to clear it
     - Make sure the field is completely empty
   - Click the "Save" button (very important!)

5. **Verify the Change**
   - After saving, the page should reload
   - The "Enforce HTTPS" section should no longer mention `kybergang.me`
   - The custom domain section should show as empty

6. **Wait for Deployment**
   - GitHub Pages will automatically rebuild your site
   - This usually takes 1-2 minutes
   - Your site will then be available at `https://osssik.github.io/aiwebpage/`

### Method 2: Disable and Re-enable GitHub Pages

If clearing the field doesn't work:

1. In the same "Pages" settings page
2. Under "Source", change from your current branch to "None"
3. Click "Save"
4. Wait a few seconds
5. Change back to your desired branch (usually "master" or "main")
6. Click "Save"
7. **Do not** enter anything in the custom domain field
8. Your site should now be available at `https://osssik.github.io/aiwebpage/`

## Important Notes

- ✅ Your repository code is already correctly configured (no CNAME file exists in any branch)
- ✅ No code changes are needed - this is purely a GitHub settings issue
- The custom domain setting is stored in GitHub's infrastructure, not in your code
- Once removed, `kybergang.me` will no longer point to this GitHub Pages site
- You can always re-add a custom domain later if needed

## Troubleshooting

**If the custom domain field appears empty but kybergang.me is still mentioned:**
- The field might contain invisible whitespace
- Try clicking in the field, selecting all (Ctrl+A), and deleting
- Make sure to click "Save" after clearing
- If it still doesn't work, try Method 2 (disable/re-enable Pages)

**If changes don't take effect immediately:**
- GitHub Pages deployments can take 1-10 minutes
- Clear your browser cache and try again
- Check the "Actions" tab in your repository to see if a deployment is running

## Final Verification

After completing the steps above, verify the change by:

1. Going back to Settings → Pages
2. Confirming the custom domain field is empty
3. Confirming "Enforce HTTPS" no longer mentions `kybergang.me`
4. Visiting `https://osssik.github.io/aiwebpage/` in your browser (may take a few minutes)

## Need Help?

If you have any issues with these steps, you can:
- Check GitHub's official documentation: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
- Contact GitHub Support
