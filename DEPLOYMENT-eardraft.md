# EarDraft Deployment Guide

This guide explains how to deploy your EarDraft web application.

## Prerequisites

- An Anthropic API key (get one at https://console.anthropic.com/)
- A way to host static files (see options below)

## Files Included

- `eardraft-app.html` - The main web application (single file, fully self-contained)
- `eardraft-prompt.md` - The system prompt (optional, editable by users)
- `DEPLOYMENT.md` - This file
- `USAGE.md` - User guide

## Deployment Options

### Option 1: Local Use (Easiest)

The simplest way to use EarDraft is to open the HTML file directly in your browser:

1. Download `eardraft-app.html` to your computer
2. Double-click the file to open it in your default browser
3. That's it! The app works entirely in your browser

**Note:** The app works fully offline except when making API calls to Anthropic.

### Option 2: GitHub Pages (Free Hosting)

Host your app on GitHub Pages for free:

1. Create a new repository on GitHub
2. Upload `eardraft-app.html` and `eardraft-prompt.md` to the repository
3. Go to Settings → Pages
4. Under "Source", select "Deploy from a branch"
5. Select the `main` branch and `/ (root)` folder
6. Click "Save"
7. Your app will be available at: `https://yourusername.github.io/repository-name/eardraft-app.html`

**With Custom Prompt:**
- If you include `eardraft-prompt.md` in the same directory, users can fetch it
- The app will automatically try to load this file on startup
- If the file is not found, it uses the embedded default prompt

### Option 3: Netlify Drop (Drag & Drop Hosting)

Deploy instantly with Netlify:

1. Go to https://app.netlify.com/drop
2. Drag and drop the `eardraft-app.html` file (and optionally `eardraft-prompt.md`)
3. Get an instant public URL
4. Free hosting with automatic SSL

### Option 4: Vercel (Static Hosting)

1. Install Vercel CLI: `npm install -g vercel`
2. In the directory with `eardraft-app.html`, run: `vercel`
3. Follow the prompts
4. Get a production URL

### Option 5: Any Static Web Host

Since this is a single HTML file, you can host it anywhere that serves static files:

- Amazon S3 + CloudFront
- Google Cloud Storage
- Azure Static Web Apps
- Your own web server
- Dropbox Public folder (if still available)

Just upload the `eardraft-app.html` file and access it via the URL.

## Customizing the System Prompt

The app includes two ways to customize the transformation prompt:

### Method 1: Edit in the App (Runtime)

1. Open the app
2. Click the "Edit Prompt" tab
3. Modify the system prompt
4. Changes are saved to your browser's local storage

### Method 2: Host a Custom Prompt File (Deployment Time)

1. Edit `eardraft-prompt.md` with your custom prompt
2. Host it in the same directory as `eardraft-app.html`
3. The app will automatically load this prompt on startup
4. Users can still override it using the in-app editor

**Prompt file location:** The app looks for `eardraft-prompt.md` in the same directory as the HTML file.

## CORS Considerations

The app is designed to avoid CORS issues:

1. **Anthropic API**: Direct calls to `api.anthropic.com` work because Anthropic's API supports CORS
2. **File uploads**: Processed entirely in the browser (no server needed)
3. **Prompt file**: If hosting `eardraft-prompt.md` separately, ensure your server allows CORS or hosts it in the same directory

## Security Notes

1. **API Keys**: Stored only in the user's browser (localStorage)
2. **No Server**: The app runs entirely client-side
3. **No Data Collection**: Nothing is sent anywhere except user's text to Anthropic API
4. **HTTPS**: Recommended when deploying publicly (GitHub Pages and Netlify provide this automatically)

## Updating the App

Since this is a single HTML file, updates are simple:

1. Download the new version of `eardraft-app.html`
2. Replace the old file with the new one
3. Clear your browser cache (Ctrl+Shift+R or Cmd+Shift+R)

## Troubleshooting

### API Errors

- **Invalid API Key**: Verify your key at https://console.anthropic.com/
- **Rate Limits**: Anthropic has rate limits on API usage
- **Network Errors**: Check your internet connection

### File Upload Issues

- **PDF not working**: Ensure you're using a modern browser (Chrome, Firefox, Safari, Edge)
- **Large files**: Very large files may take time to process or may exceed browser memory limits
- **DOCX formatting**: The app extracts raw text, some formatting may be lost

### Prompt Not Loading

- **External prompt file**: Ensure `eardraft-prompt.md` is in the same directory and your server allows fetching it
- **CORS errors**: Host the prompt file in the same directory as the HTML file
- **Fallback**: The app always has an embedded default prompt that works even if the external file fails

## Browser Compatibility

The app works in all modern browsers:

- ✅ Chrome/Edge (Chromium) 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

Older browsers may not support all features (especially PDF and DOCX parsing).

## Cost Considerations

- **Hosting**: Free (GitHub Pages, Netlify) or very cheap (S3, Vercel)
- **API Usage**: You pay Anthropic based on tokens used (input + output)
  - Claude Sonnet 4: $3 per million input tokens, $15 per million output tokens
  - Typical document: A few cents per transformation
- **No Ongoing Costs**: No servers, databases, or maintenance required

## Support

For issues with:
- **The app itself**: Check the USAGE.md file or review the code
- **Anthropic API**: Visit https://docs.anthropic.com/
- **Hosting platforms**: Consult their documentation

## License

This app is provided as-is. Feel free to modify, distribute, and use as needed.

---

**Questions?** Check USAGE.md for instructions on how to use the app once it's deployed.
