# Deployment Instructions

## Before Deploying to Vercel

Before deploying to Vercel, make sure to update the base URLs in all HTML files to match your deployment URL.

### Automated Way

Run the provided script to automatically update all HTML files:

```bash
node fix-urls.js
```

This script will update all HTML files in the `html/` and `new-website/` directories to use the correct base URL.

### Manual Way

If the script doesn't work, you can manually update the base URL in each HTML file:

1. Open each HTML file in the `html/` directory
2. Find the line with `<base href="https://prime2-pv460h8te-lodrlodrrs-projects.vercel.app"/>`
3. Replace it with `<base href="https://primeblacklist.vercel.app"/>`

Files that need to be updated:
- html/index.html
- html/login.html
- html/dashboard.html
- html/settings.html
- html/features.html
- html/pricing.html
- html/contact.html
- html/about.html
- html/checkuser.html
- html/Banned.html
- new-website/index.html
- new-website/index-complete.html
- new-website/features.html
- new-website/pricing.html
- new-website/contact.html
- new-website/about.html

## Environment Variables

Make sure to set the following environment variables in your Vercel project:

- DISCORD_CLIENT_ID
- DISCORD_CLIENT_SECRET
- DISCORD_CALLBACK_URL (should be https://primeblacklist.vercel.app/auth/discord/callback)
- SESSION_SECRET
- MONGODB_URI
- MONGODB_DB_NAME

## Deployment Process

1. Push your code to GitHub
2. Connect your GitHub repository to Vercel
3. Set the environment variables in the Vercel dashboard
4. Deploy the project
5. Update your Discord application's OAuth2 redirect URL to match your Vercel deployment URL