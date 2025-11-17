# GitHub OAuth App Setup Guide

## Problem
The current GitHub OAuth credentials are configured for the original developer's Vercel domain. You need to create your own GitHub OAuth App for the authentication to work on your domain.

## Step-by-Step Setup

### 1. Create a New GitHub OAuth App

1. Go to: https://github.com/settings/developers
2. Click **"OAuth Apps"** in the left sidebar
3. Click **"New OAuth App"** button
4. Fill in the details:

#### For Replit Deployment:
```
Application Name: CodeSyncer AI (or any name you want)
Homepage URL: https://YOUR-REPLIT-URL.replit.dev
Authorization callback URL: https://YOUR-REPLIT-URL.replit.dev/
```

**Your current Replit URL is:**
```
https://9c303066-731c-4f1d-b45e-789cada31ea9-00-28xze0rs9q4mx.sisko.replit.dev
```

#### For Vercel Deployment:
```
Application Name: CodeSyncer AI
Homepage URL: https://your-domain.vercel.app
Authorization callback URL: https://your-domain.vercel.app/
```

5. Click **"Register application"**

### 2. Get Your Credentials

After creating the app, you'll see:
- **Client ID** - Copy this
- **Client Secret** - Click "Generate a new client secret" and copy it

### 3. Add Credentials to Replit Secrets

1. In Replit, click on **"Tools"** in the left sidebar
2. Click on **"Secrets"**
3. Add these two secrets:

**Secret 1:**
- Key: `VITE_GITHUB_CLIENT_ID`
- Value: (paste your Client ID from GitHub)

**Secret 2:**
- Key: `VITE_GITHUB_CLIENT_SECRET`
- Value: (paste your Client Secret from GitHub)

4. Click "Add Secret" for each one

**Note:** The code is already configured to use these environment variables. You don't need to edit any code files!

### 4. Important Security Note ⚠️

**The current setup is for DEMO purposes only!** 

In production:
- Never expose Client Secret in frontend code
- Use a backend server to handle OAuth token exchange
- Use environment variables for secrets

For now, this will work for testing, but be aware of the security implications.

### 5. For Multiple Domains

If you want to deploy on both Replit AND Vercel:

**Option 1: Create separate OAuth apps**
- One OAuth app for Replit
- One OAuth app for Vercel
- Use different credentials in each deployment

**Option 2: Use a single app with multiple callback URLs**
GitHub allows multiple callback URLs. Add both:
```
https://YOUR-REPLIT-URL.replit.dev/
https://your-domain.vercel.app/
```

---

## How Structure Syncing Works

The app already preserves folder structure correctly:

### Folder Upload Mode:
- Maintains exact folder hierarchy
- Preserves file paths
- No AI processing
- Direct GitHub upload

### ZIP Upload Mode:
- Extracts and preserves folder structure
- Maintains file organization
- No AI processing
- Direct GitHub upload

### Example:
If you upload this structure:
```
my-project/
├── src/
│   ├── index.js
│   └── utils.js
└── package.json
```

It will sync to GitHub exactly like this:
```
your-repo/
├── src/
│   ├── index.js
│   └── utils.js
└── package.json
```

---

## Testing After Setup

1. Click "Connect with GitHub"
2. Authorize the app
3. Upload a folder or ZIP
4. Enter a repository name
5. Click "Sync to GitHub"
6. Check your GitHub account for the new repository!

---

## Troubleshooting

**Error: "redirect_uri is not associated with this application"**
- Make sure you added the correct callback URL in GitHub OAuth settings
- The callback URL must match exactly (including https:// and trailing /)

**Error: "Bad credentials"**
- Double-check your Client ID and Client Secret
- Make sure there are no extra spaces when copying

**Files not syncing**
- Make sure you're in Folder or ZIP mode (not Paragraph mode)
- Check that files were successfully uploaded (preview panel should show them)
- Verify you have GitHub repo scope permissions
