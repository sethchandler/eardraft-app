# 🎧 EarDraft Web Application

Transform reading-oriented prose into listening-optimized text.

## What is EarDraft?

EarDraft is a web application that transforms text optimized for reading into text optimized for listening. When content will be read aloud with flat, neutral vocal delivery—like podcasts, audiobooks, or TTS systems—it needs special optimization to maintain clarity and comprehension.

This app uses Claude AI to apply systematic transformations that ensure your text works perfectly in audio format.

## Features

✅ **Single-file web app** - No installation, no server required  
✅ **Multiple file formats** - Supports .txt, .md, .docx, and .pdf  
✅ **Multiple LLM providers** - Anthropic, OpenAI, Google, or OpenRouter  
✅ **Drag & drop upload** - Easy file handling  
✅ **Editable system prompt** - Customize transformation rules  
✅ **Fully client-side** - Your data stays in your browser  
✅ **No CORS issues** - Direct API calls to providers  
✅ **Bring Your Own Key** - Use your own API key  
✅ **Free to host** - Deploy to GitHub Pages, Netlify, or use locally

## LLM Provider Support

EarDraft works with multiple AI providers:

- **Anthropic (Claude)** - Recommended for best quality, Claude Sonnet 4/4.5
- **OpenAI (GPT)** - GPT-4o, GPT-4 Turbo models
- **Google (Gemini)** - Free tier available, Gemini 2.0 Flash
- **OpenRouter** - Access to multiple models including free options

Each provider's API key is stored separately in your browser's local storage.

## Quick Start

### 1. Get the Files

You should have these files:
- `eardraft-app.html` - The main application
- `eardraft-prompt.md` - The system prompt (customizable)
- `DEPLOYMENT-eardraft.md` - Deployment instructions
- `USAGE-eardraft.md` - User guide
- `README.md` - This file

### 2. Get an API Key

Choose your preferred provider and get an API key:

**Anthropic (Claude)** - Recommended
1. Go to https://console.anthropic.com/
2. Create an account or sign in
3. Generate an API key
4. Keep it handy!

**OpenAI**
1. Go to https://platform.openai.com/api-keys
2. Create or sign in
3. Create a new secret key

**Google Gemini**
1. Go to https://aistudio.google.com/app/apikey
2. Create an API key
3. Free tier available!

**OpenRouter**
1. Go to https://openrouter.ai/keys
2. Create a key
3. Free models available!

### 3. Use the App

**Option A: Local Use (Easiest)**
1. Open `eardraft-app.html` in your web browser
2. Select your LLM provider
3. Enter your API key
4. Upload or paste text
5. Click "Transform for Listening"
6. Done!

**Option B: Deploy Online**
- See `DEPLOYMENT-eardraft.md` for hosting options
- GitHub Pages, Netlify, Vercel, or any static host

## What Gets Transformed?

### Key Changes

EarDraft applies these transformations:

1. **Sentence Structure**: Long, complex sentences → Short, clear sentences
2. **Transitions**: "Furthermore..." → "Next," "The result is this"
3. **References**: "As discussed..." → Full restatements
4. **Terminology**: Consistent word repetition (no synonym variation)
5. **Enumeration**: Explicit numbering and sequencing
6. **Citations**: "(Smith, 2023)" → "In 2023, Smith found..."

### What Stays the Same

- ✅ All meaning and content
- ✅ Intellectual rigor
- ✅ Factual accuracy
- ✅ Document structure

## Example

**Before (Reading-Oriented):**
> The doctrine of substantive due process, which emerged from the Fourteenth Amendment's prohibition against state deprivation of life, liberty, or property without due process of law, has been the subject of considerable judicial debate.

**After (Listening-Optimized):**
> The Fourteenth Amendment says states cannot take away life, liberty, or property without due process. From this came substantive due process. This doctrine has sparked judicial debate.

## Use Cases

- 📻 **Podcasts** - Convert blog posts to audio scripts
- 🎙️ **Presentations** - Transform papers to spoken content
- 📱 **TTS Systems** - Optimize for text-to-speech
- 🎧 **Audiobooks** - Prepare manuscripts for narration
- ♿ **Accessibility** - Improve screen reader content
- 🎤 **Speeches** - Convert documents to oral delivery

## Customization

### Edit the System Prompt

1. Open the app
2. Click the "Edit Prompt" tab
3. Modify the transformation instructions
4. Changes apply immediately

### Host a Custom Prompt

1. Edit `eardraft-prompt.md`
2. Host it with `eardraft-app.html`
3. The app will automatically load your custom prompt

## Documentation

- **[USAGE-eardraft.md](USAGE-eardraft.md)** - Complete usage instructions
- **[DEPLOYMENT-eardraft.md](DEPLOYMENT-eardraft.md)** - Deployment and hosting guide
- **[eardraft-prompt.md](eardraft-prompt.md)** - The transformation guidelines (editable)

## Technical Details

### Architecture

- **Frontend**: Single HTML file with embedded React, CSS, and JavaScript
- **LLM**: Anthropic Claude Sonnet 4 via API
- **File Processing**: Client-side parsing (Mammoth.js for DOCX, PDF.js for PDF)
- **Storage**: localStorage for API key only
- **No Backend**: Fully client-side application

### Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

### File Format Support

| Format | Extension | Notes |
|--------|-----------|-------|
| Plain Text | .txt | Direct import |
| Markdown | .md | Direct import |
| Word | .docx | Text extraction (formatting lost) |
| PDF | .pdf | Text extraction (may vary by PDF type) |

## Privacy & Security

- **API Key**: Stored only in your browser's localStorage
- **Your Text**: Sent only to Anthropic API for transformation
- **No Tracking**: Zero analytics or data collection
- **No Server**: Everything runs in your browser
- **HTTPS**: Recommended for hosted deployments

## Cost

### Hosting
- **Free**: GitHub Pages, Netlify Drop
- **Very cheap**: Vercel, S3, any static host
- **Local use**: $0

### API Usage
- Anthropic Claude Sonnet 4: ~$3-15 per million tokens
- Typical document (1 page): $0.003-0.01 per transformation
- You only pay for what you use

## Troubleshooting

### Common Issues

**"Please enter your API key"**
- Get a key at https://console.anthropic.com/

**"API request failed"**
- Check your API key is valid
- Ensure you have API credits
- Check your internet connection

**File won't upload**
- Verify file format (.txt, .md, .docx, .pdf)
- Try a different browser
- Check file isn't corrupted

**Prompt not loading**
- The app has an embedded default prompt
- External prompt needs to be in same directory
- Custom prompts can be edited in-app

See `USAGE-eardraft.md` for more troubleshooting tips.

## Development

### Source Files

This is a generated application from the **eardraft skill**. 

Key files:
- Main app: `eardraft-app.html` (single file, ~500 lines)
- System prompt: `eardraft-prompt.md` (editable markdown)

### Customizing the App

The app is self-contained in a single HTML file. To modify:

1. Open `eardraft-app.html` in a text editor
2. Find the `<script type="text/babel">` section for React code
3. Find the `<style>` section for CSS
4. Make your changes
5. Save and refresh in browser

### API Integration

Core transformation call:
```javascript
fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': apiKey,
    'anthropic-version': '2023-06-01'
  },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 16000,
    system: systemPrompt, // From eardraft-prompt.md
    messages: [{
      role: 'user',
      content: `Transform the following text...${inputText}`
    }]
  })
})
```

## About the Skill

This app implements the **EarDraft skill** for Claude. The skill can also be:
- Used directly in Claude.ai
- Integrated into custom workflows
- Applied via API to any text

The transformation guidelines are based on principles of auditory comprehension and syntactic clarity for neutral vocal delivery.

## Version Info

- **Generated**: 2025-11-03
- **Version**: 2.0 (Multi-provider support)
- **Source Skill**: eardraft.skill (v1.0)
- **Models**: Claude Sonnet 4+, GPT-4o+, Gemini 2.0+
- **Generator**: skill2app

## License

This application is provided as-is. Feel free to use, modify, and distribute.

## Support

- **Usage questions**: See `USAGE-eardraft.md`
- **Deployment help**: See `DEPLOYMENT-eardraft.md`
- **Anthropic API**: https://docs.anthropic.com/
- **Skill issues**: Review the source `eardraft-prompt.md`

---

**Ready to transform your text for listening?** Open `eardraft-app.html` and get started!
