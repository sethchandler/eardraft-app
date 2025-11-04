# EarDraft: Text-to-Listening Transformation Tool

## Core Purpose
Transform reading-oriented prose into listening-optimized text that works perfectly when read aloud with flat, neutral vocal delivery (TTS, podcasts, audiobooks). The tool rewrites text to ensure comprehension through sound alone, without relying on visual formatting, intonation, or gestures.

## Multi-Provider AI Integration

**Supported AI Providers:**
- **OpenAI**: GPT-5, GPT-5 Mini, GPT-5 Nano
- **Anthropic Claude**: Claude Sonnet 4.5 (recommended), Claude Haiku 4.5, Claude Opus 4.1
- **Google Gemini**: Gemini 2.5 Pro (recommended), Gemini 2.5 Flash, Gemini 2.5 Flash-Lite
- **OpenRouter**: Proxy access to multiple models including all above options

**API Key Management:**
- Local browser storage (localStorage) for all API keys
- Never transmitted except directly to chosen provider
- Provider-specific instructions for obtaining keys
- Per-provider key management with secure password input fields

## Multilingual Prompt System (6 Languages)

Each language has culturally and linguistically optimized transformation guidelines loaded from external files:

**1. English** (`prompts/english.md`)
- Syntax-driven rhythm, varied sentence lengths
- Transparent logical connectives
- Anti-patterns: No staccato fragments, no motivational speaker cadence, no false intimacy
- TTS markup guidance with concrete good/bad examples

**2. French** (`prompts/french.md`)
- Discourse particles: donc, du coup, en fait, bref, enfin
- Regional variants: métropolitain (moderate rhythm), belge (formal), canadien (direct, faster)
- Melodic phrase structure matching French oral rhythm

**3. Spanish** (`prompts/spanish.md`)
- Regional variants: peninsular (formal leísmo), mexicano (diminutives), rioplatense (voseo), caribeño (rapid elision)
- Conversational markers: entonces, pues, bueno, o sea
- Natural oral connectors for Spanish-speaking audiences

**4. Italian** (`prompts/italian.md`)
- Melodic phrasing and emotive connectors: allora, insomma, dunque, cioè
- Rhythmic sentence construction matching Italian speech patterns
- Balance between formality and conversational warmth

**5. German** (`prompts/german.md`)
- Formal vs conversational register guidance
- Compound sentence rhythms and subordinate clause handling
- Discourse particles: also, nun, eben, halt

**6. Portuguese** (`prompts/portuguese.md`)
- Brazilian Portuguese focus
- Discourse particles: né, então, pois é, tipo
- Colloquial rhythm patterns for Brazilian audiences

**Language Selection:**
- Dropdown selector with persistent localStorage state
- Automatic prompt file loading from `prompts/{language}.md`
- Fallback to embedded prompts if external files unavailable
- Real-time switching between languages

## Output Format System (6 TTS Platforms)

**1. Plain Text** (default)
- Clean prose without markup
- Optimized syntax and structure only

**2. ElevenLabs (with tags)**
- Inline [AudioTags] for precise TTS control
- Available tags: [pause:short/medium/long], [emphasis], [speed:slow/fast/normal]
- Detailed timing specs: short=0.5s, medium=1s, long=2s
- Critical artistic guidance: Use tags sparingly (2-4 pause tags, 1-2 emphasis tags per paragraph max)
- Good vs bad examples showing natural flow vs mechanical overtagging

**3. ElevenLabs (implicit)**
- No visible tags
- Punctuation-based pacing guidance
- Periods for 0.5-1s pauses, em dashes for 1-2s dramatic pauses, paragraph breaks for 2-3s section pauses

**4. SSML - Amazon Polly**
- `<break>` with time/strength attributes
- `<emphasis>` with level control
- `<prosody>` for rate/pitch/volume
- `<amazon:breath>` for natural breathing sounds
- `<phoneme>`, `<say-as>`, `<lang>` tags
- Must wrap in `<speak>` root element

**5. SSML - Google Cloud TTS**
- `<break>` with time/strength (x-weak through x-strong)
- `<emphasis>` with four levels
- `<prosody>` with semitone pitch adjustment
- `<say-as>` for dates, times, cardinals, ordinals, etc.
- `<sub>` for pronunciation substitution
- `<phoneme>` with IPA alphabet

**6. SSML - Microsoft Azure TTS**
- All standard SSML tags
- `<mstts:express-as>` for emotional styles (cheerful, sad, angry, newscast, etc.)
- Style degree control (0.01-2.0 intensity multiplier)
- Role attributes for character voices
- Percentage-based pitch adjustment
- Audio insertion capability

**Format Features:**
- Language-specific instructions for each format (all 6 languages)
- Dropdown selector with persistent state
- Instructions automatically appended to transformation requests
- Detailed tag specifications to help lesser AI models understand syntax

## Custom Instructions System

**Per-Transformation Context:**
- Textarea field for audience-specific guidance
- Examples: "Assume the audience is 12 years old", "This is for medical professionals", "Assume the audience is nervous"
- Instructions appended to user message in selected language
- Persistent across sessions via localStorage
- Does not modify global system prompt

## File Input Support

**Supported Formats:**
- **.txt** - Plain text files
- **.md** - Markdown files
- **.docx** - Word documents (via mammoth.js)
- **.pdf** - PDF files (via pdf.js with full text extraction)

**Input Methods:**
- Drag and drop file upload
- File picker dialog
- Direct text paste into textarea
- Visual drag-over feedback

## System Prompt Management

**External File Architecture:**
- Primary source: `prompts/{language}.md` files
- Automatic loading on startup and language change
- Enhanced error handling with user-visible status messages
- Fallback to embedded LANGUAGE_PROMPTS object if file fetch fails

**Prompt Management Features:**
- **Save to File**: Download current prompt as markdown file
- **Load from File**: Upload custom prompt file to replace system prompt
- **Reset to Default**: Reload from language-specific external file or embedded fallback
- **Live Editing**: Edit prompt directly in expandable textarea (collapsible section)
- **Visual Feedback**: Success/error/info status messages for all operations

## Core Transformation Guidelines

**Anti-Pattern Prevention:**
- No staccato fragmentation (robotic one-sentence declarations)
- No motivational speaker cadence or breathless patterns
- No commands or overly prescriptive imperatives
- No emotion projection or false intimacy
- No dumbing down with one-word emphasis patterns
- No transformation of informative content into sales copy

**What to Do:**
- Maintain respect for intelligent audiences
- Preserve original intent and voice (informative stays informative, analytical stays analytical)
- Use conversational sentence variety with natural mixing of lengths
- Keep nuance and conditionality (might, could, in some cases)
- Add orienting phrases when genuinely helpful
- Test for parody (avoid corporate trainer/infomercial tone)

**TTS Markup Philosophy (Critical):**
- **NEVER over-tag text** - Tags are subtle seasoning, not the main dish
- Natural speech rhythm comes from good writing, not excessive markup
- Pause tags ONLY for major topic shifts, dramatic effect (2-4 max per paragraph), breathing room after dense content
- Emphasis tags ONLY for truly critical words (1-2 max per paragraph), technical terms being defined, crucial distinctions
- Write for human voice first, tag strategically second
- Goal: 2-5 strategic tags per paragraph maximum

**Structural Techniques:**
- Syntax as rhythm (mix short sentences for emphasis with longer ones for reasoning)
- Paragraphs as audible units (one conceptual move per paragraph)
- Transparent logical connectives (Next, But that view fails, Now consider)
- Self-refreshing arguments (reiterate thesis every few paragraphs)
- Citations integrated syntactically (no mid-sentence strand)
- Auditory cohesion through term repetition (not synonym variation)
- Imageable nouns and active verbs for visualization
- Controlled density through enumeration
- Short referential distance (micro-redundancy vs distant pronouns)
- Monotone robustness (no clauses dependent on inflection)

## User Interface Features

**Layout:**
- Two-column design: input (left) and output (right)
- Responsive text areas with auto-sizing
- Clear visual hierarchy with section headings
- Status message banner (success/error/info states)

**Provider Configuration Panel:**
- Provider dropdown (4 options)
- Model dropdown (dynamically populated based on provider)
- API key input (password field)
- Collapsible instructions for obtaining API keys
- Security notice about local-only storage

**Language & Format Controls:**
- Language selector dropdown (6 languages)
- Output format dropdown (6 formats)
- Custom instructions textarea
- All selections persist via localStorage

**Action Buttons:**
- **Transform for Listening**: Primary action, processes text through selected AI
- **Save Prompt to File**: Download current system prompt
- **Load Prompt from File**: Upload custom prompt
- **Reset to Default**: Restore language-specific default prompt

**Status Feedback:**
- Real-time processing indicator
- Color-coded status messages (success=green, error=red, info=blue)
- Detailed error reporting for API failures
- File loading progress messages

## Technical Implementation Details

**Architecture:**
- Single-file React 18 application (eardraft-app.html)
- Babel Standalone for JSX transformation
- No build process required - runs directly in browser

**Dependencies:**
- React 18.2.0 (CDN)
- mammoth.js (DOCX conversion)
- pdf.js (PDF text extraction)
- Native Fetch API for all HTTP requests

**State Management:**
- React hooks (useState, useEffect)
- localStorage for persistence across sessions
- Stored keys: eardraft_provider, eardraft_{provider}_key, eardraft_language, eardraft_customInstructions, eardraft_outputFormat

**API Integration:**
- Provider-specific API endpoints
- Streaming responses for real-time output (character-by-character display)
- Error handling with user-friendly messages
- API key validation before transformation

**Security:**
- API keys stored in browser localStorage only
- Keys never transmitted except to chosen provider's API
- Password-type input fields for key entry
- Clear messaging about data privacy

## Use Cases

1. **Podcast Script Preparation**: Convert written articles into podcast-ready scripts
2. **Audiobook Production**: Transform books/chapters for audiobook narration
3. **TTS Content Optimization**: Prepare content for text-to-speech platforms (ElevenLabs, Amazon Polly, Google TTS, Azure TTS)
4. **Accessibility**: Make written content more accessible for audio consumption
5. **Multilingual Audio Content**: Create listening-optimized content in 6 languages
6. **Educational Materials**: Transform lecture notes into audio-friendly formats with audience-specific customization
7. **Legal/Professional Audio**: Convert technical documents for professional audio consumption with proper terminology handling

## Key Differentiators

- **Cultural Linguistic Nuance**: Not just translation, but culturally-appropriate spoken patterns for each language
- **Anti-Pattern Focus**: Explicit guidance against common AI failures (over-tagging, motivational speaker tone, staccato fragments)
- **Format Versatility**: Support for multiple TTS platforms with platform-specific optimization
- **Prompt Transparency**: Full visibility and editability of transformation guidelines
- **Audience Customization**: Per-transformation context without modifying global prompts
- **Privacy-First**: All processing through user's own API keys, no third-party data collection
