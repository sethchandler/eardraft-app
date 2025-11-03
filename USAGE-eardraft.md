# EarDraft Usage Guide

Learn how to transform your reading-oriented text into listening-optimized content.

## Quick Start

1. **Choose Your LLM Provider**
   - Anthropic (Claude) - Recommended for best results
   - OpenAI (GPT) - Fast and capable
   - Google (Gemini) - Free tier available
   - OpenRouter - Multiple models, some free

2. **Get an API Key**
   - **Anthropic**: Go to https://console.anthropic.com/settings/keys
   - **OpenAI**: Go to https://platform.openai.com/api-keys
   - **Google**: Go to https://aistudio.google.com/app/apikey
   - **OpenRouter**: Go to https://openrouter.ai/keys

3. **Open the App**
   - Open `eardraft-app.html` in your browser (or visit your hosted URL)

4. **Configure Settings**
   - Select your LLM provider from the dropdown
   - Choose your preferred model
   - Enter your API key
   - Click "How to get API key" for detailed instructions

5. **Add Your Text**
   - Upload a file (.txt, .md, .docx, or .pdf), OR
   - Paste text directly into the input box

5. **Transform**
   - Click "✨ Transform for Listening"
   - Wait while the AI transforms your text

6. **Use the Output**
   - Copy to clipboard, OR
   - Download as a markdown file

## Features

### Multiple LLM Providers

EarDraft supports four major AI providers:

**Anthropic (Claude)** - Recommended
- Models: Claude Sonnet 4, Sonnet 4.5, Opus 4.1, Haiku 4.5
- Best for: High-quality transformations, nuanced understanding
- Cost: ~$3-15 per million tokens
- Setup: Requires API key + credits

**OpenAI (GPT)**
- Models: GPT-4o, GPT-4o Mini, GPT-4 Turbo
- Best for: Fast processing, reliable results
- Cost: Varies by model
- Setup: Requires API key + billing enabled

**Google (Gemini)**
- Models: Gemini 2.0 Flash, Gemini 1.5 Pro/Flash
- Best for: Cost-conscious users, free tier available
- Cost: Free tier available, then pay-as-you-go
- Setup: API key only (free tier requires no payment)

**OpenRouter**
- Models: Multiple providers + free models
- Best for: Trying different models, free options
- Cost: Varies by model, some free
- Setup: API key + credits (unless using free models)

Your API keys are stored separately for each provider in your browser's local storage.

### File Upload

EarDraft supports multiple file formats:

- **Plain Text (.txt)**: Direct import
- **Markdown (.md)**: Direct import
- **Word Documents (.docx)**: Extracts text content
- **PDF (.pdf)**: Extracts text from all pages

**Two ways to upload:**
1. **Drag & Drop**: Drag a file onto the upload zone
2. **Choose File**: Click the button to browse for a file

### Manual Text Entry

Don't have a file? No problem:
- Just paste or type directly into the input text area
- Great for quick transformations or web content

### The Transformation

EarDraft applies systematic transformations that ensure your text works perfectly when read aloud:

#### What Gets Changed:

1. **Sentence Structure**
   - Long, complex sentences → Short, clear sentences
   - Each sentence carries one complete idea
   - Natural pauses created through syntax

2. **Transitions**
   - "Furthermore, consequently..." → "Next," "The result is this"
   - Plain language that works in monotone

3. **References**
   - "As discussed above..." → Full restatement
   - Listeners can't scroll back, so text self-refreshes

4. **Terminology**
   - Consistent word choice (no synonym variation)
   - Repetition for auditory reinforcement

5. **Complex Ideas**
   - Explicit numbering and sequencing
   - "There are three reasons. First... Second... Third..."

6. **Citations**
   - "(Smith, 2023)" → "In a 2023 study, Smith found that..."
   - Integrated smoothly into sentences

#### What Stays the Same:

- ✅ All meaning and content
- ✅ Intellectual rigor
- ✅ Factual accuracy
- ✅ Document structure (headings, sections)

### Output Options

Once transformation is complete, you can:

1. **Copy to Clipboard**
   - Click "📋 Copy"
   - Paste anywhere you need it

2. **Download as File**
   - Click "💾 Download"
   - Saves as `eardraft-output.md`
   - Markdown format (works in most text editors)

### Customizing the Prompt

Want to adjust how transformations work? Edit the system prompt:

1. Click the **"Edit Prompt"** tab
2. Modify the transformation instructions
3. Changes apply immediately to future transformations
4. Click **"Reset to Default"** to restore original behavior

**What you can customize:**
- Sentence length preferences
- Emphasis on specific guidelines
- Special instructions for your domain (legal, technical, academic)
- Additional transformation rules

## Use Cases

### Podcasts & Audio Content

Transform written articles or scripts:
- Blog posts → Podcast scripts
- Research papers → Audio presentations
- Technical docs → Tutorial narration

**Why it helps:** Written prose uses visual cues (formatting, italics, em-dashes) that don't work in audio. EarDraft converts these to syntactic clarity.

### Text-to-Speech (TTS)

Prepare content for TTS systems:
- Educational content
- Audiobooks
- Voice assistants
- Accessibility tools

**Why it helps:** TTS systems read with flat, neutral delivery. EarDraft optimizes text so meaning survives monotone voicing.

### Presentations & Speeches

Convert written documents to spoken presentations:
- Conference papers → Oral presentations
- Reports → Executive briefings
- Proposals → Pitch scripts

**Why it helps:** What reads well on paper often doesn't flow when spoken. EarDraft makes the transition smooth.

### Accessibility

Make content more accessible:
- Screen reader optimization
- Cognitive accessibility
- Learning disabilities support

**Why it helps:** Clear, explicit language with self-refreshing context helps listeners who can't easily review or skim.

## Tips for Best Results

### Input Text Quality

✅ **Good:**
- Complete documents or sections
- Proper paragraphs and structure
- Clear topic boundaries

❌ **Challenging:**
- Bullet points without context
- Tables or diagrams (these need manual handling)
- Highly technical notation

### Length Considerations

- **Short texts** (1-2 paragraphs): Quick transformation
- **Medium texts** (1-10 pages): Optimal use case
- **Long texts** (10+ pages): May take longer, consider breaking into sections

### Document Formats

- **Best**: Plain text (.txt) or Markdown (.md)
- **Good**: Word documents (.docx)
- **Works**: PDFs (.pdf), but formatting may affect extraction

## Troubleshooting

### "Please enter your API key"

- You haven't entered an Anthropic API key yet
- Get one at https://console.anthropic.com/

### "API request failed"

Common causes:
- **Invalid API key**: Check your key is correct
- **Insufficient credits**: Add credits to your Anthropic account
- **Rate limit**: Wait a moment and try again
- **Network issue**: Check your internet connection

### "Error reading file"

- **Unsupported format**: Use .txt, .md, .docx, or .pdf
- **Corrupted file**: Try a different file
- **Too large**: Browser memory limits may be exceeded

### Output seems incomplete

- **Long documents**: May exceed token limits
- **Solution**: Break into smaller sections
- **Alternative**: Use Claude.ai with the eardraft skill directly

### Prompt not loading

- The app will use the embedded default prompt automatically
- Custom prompts need to be in the same directory as the HTML file

## Privacy & Security

### Your API Keys

- Stored in your browser's localStorage (one per provider)
- Never sent anywhere except your chosen provider's API
- Cleared if you clear browser data
- Each provider's key is stored separately

### Your Documents

- Processed entirely in your browser
- Sent only to your chosen provider's API for transformation
- Not stored anywhere by this app
- Follow your provider's privacy policy for API usage

### No Tracking

- This app collects zero analytics
- No cookies except localStorage for your API key
- No external scripts except React, Babel, and file parsers

## Keyboard Shortcuts

- **Ctrl/Cmd + V**: Paste text into input
- **Ctrl/Cmd + A**: Select all in text area
- **Ctrl/Cmd + C**: Copy selected text
- **Ctrl/Cmd + Enter**: (When focused in input) Transform text

## Cost Estimate

Pricing varies by provider (as of the app's creation):

**Anthropic Claude:**
- Claude Sonnet 4: ~$3 input / $15 output per million tokens
- Claude Haiku 4.5: Lower cost option

**OpenAI:**
- GPT-4o: ~$2.50 input / $10 output per million tokens
- GPT-4o Mini: Lower cost option

**Google Gemini:**
- Free tier: 15 requests per minute, 1500 per day
- Paid: ~$1.25 input / $5 output per million tokens (varies)

**OpenRouter:**
- Varies by model
- Some models are free (rate-limited)

**Rough estimates for 1-page transformation (500 words ≈ 700 tokens):**
- Anthropic: $0.003-0.01
- OpenAI: $0.002-0.01
- Google: Free (within limits) or $0.001-0.005
- OpenRouter: Free to similar

Actual costs vary based on document complexity and output length.

## Getting Help

### Documentation

- **This file**: Usage instructions
- **DEPLOYMENT.md**: Setup and hosting instructions
- **eardraft-prompt.md**: The transformation guidelines (editable)

### Anthropic Resources

- API Docs: https://docs.anthropic.com/
- Console: https://console.anthropic.com/
- Support: https://support.anthropic.com/

### The Skill

This app implements the "eardraft" skill. You can also:
- Use it directly in Claude.ai by uploading the skill
- Ask Claude to use the eardraft skill on your text
- Integrate the prompt into your own workflows

## Advanced Usage

### Batch Processing

For multiple documents:
1. Transform each one individually, OR
2. Use the Anthropic API directly with the system prompt from `eardraft-prompt.md`

### Custom Workflows

The system prompt can be:
- Integrated into your own applications
- Used with other LLMs (may need adaptation)
- Modified for specialized domains

### API Integration

Want to integrate EarDraft into your own app? The core is just:
- System prompt from `eardraft-prompt.md`
- User text as the message
- Anthropic API call with Claude Sonnet 4

Check the app source code for the exact API call structure.

---

## Examples

### Before (Reading-Oriented)

> The microservices architecture, by virtue of its distributed nature and the independence it affords to individual service components, necessitates robust inter-service communication protocols and comprehensive monitoring infrastructure to maintain system reliability.

### After (Listening-Optimized)

> Microservices work as independent components. Each component operates separately. This independence creates a challenge. The components must communicate reliably. The system also needs comprehensive monitoring. Without both, reliability suffers.

---

**Ready to transform?** Open the app and try it out!
