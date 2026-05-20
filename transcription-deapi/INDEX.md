# Transcription Skill - Complete Reference

## Overview
AI-powered audio and video transcription using OpenAI Whisper via deAPI.

**Location:** `/sessions/loving-optimistic-faraday/mnt/Skills/transcription-deapi/`

## File Structure
```
transcription-deapi/
├── SKILL.md                    # Main skill definition
├── README.md                   # Full documentation & reference
├── SETUP.md                    # Installation & setup guide
├── INDEX.md                    # This file
└── commands/
    ├── transcribe.md           # Basic transcription command
    └── transcribe-advanced.md  # Advanced options & features
```

## Quick Links

### Getting Started
- **New to this skill?** → Start with [SETUP.md](SETUP.md)
- **Need help?** → Read [README.md](README.md)
- **Want details?** → Check [SKILL.md](SKILL.md)

### Commands
- **`/transcribe`** → Basic transcription
  - File: [commands/transcribe.md](commands/transcribe.md)
  - For: YouTube, audio files, video files, social media

- **`/transcribe-advanced`** → Advanced options
  - File: [commands/transcribe-advanced.md](commands/transcribe-advanced.md)
  - For: Custom models, formats, languages, speaker detection

## Installation Checklist

- [ ] Visit https://deapi.ai and create account
- [ ] Generate API key from dashboard
- [ ] Set environment variable: `export DEAPI_API_KEY=sk_...`
- [ ] Verify setup: `curl -s "https://api.deapi.ai/api/v1/client/balance" -H "Authorization: Bearer $DEAPI_API_KEY"`
- [ ] Try first transcription: `/transcribe https://youtube.com/watch?v=...`

## Key Features

✓ Transcribe YouTube, Twitter/X, Twitch, audio/video files
✓ Support for 99+ languages with auto-detection
✓ Multiple output formats (JSON, VTT, SRT, TXT, CSV)
✓ Speaker identification & diarization
✓ Confidence scores & metadata
✓ 4 Whisper models (Base, Small, Medium, Large)
✓ Fast processing (5-30 minutes per hour of audio)
✓ Free tier with $5 credit (~2-5 hours)

## Commands Reference

### Basic
```
/transcribe <url>
```

### Advanced
```
/transcribe-advanced <url> --model WhisperLargeV3 --language en --format vtt
```

## Supported Platforms

- YouTube (videos, shorts, live)
- Twitter/X (tweets, spaces, clips)
- Twitch (VODs, clips)
- Kick (streams, replays)
- Vimeo, Dailymotion, Rumble
- Direct media URLs (MP3, WAV, MP4, WebM, etc)

## Supported Languages

English, Spanish, French, German, Italian, Portuguese, Russian, Chinese, Japanese, Arabic, Hindi, and 89+ more.

## Pricing

**Free Tier:**
- $5 USD credit
- 2-5 hours of transcription
- No credit card required

**Paid:**
- ~$0.0005 per minute
- Very affordable for professional use

## File Descriptions

### SKILL.md
- Skill metadata & name
- Command registry
- Quick examples
- Setup instructions
- Error handling summary

### README.md  
- Comprehensive documentation
- All supported formats explained
- Model comparison & selection
- Language support list
- Pricing details
- Advanced examples
- Troubleshooting guide

### SETUP.md
- Step-by-step installation
- API key registration
- Environment variable setup
- Verification commands
- First transcription example
- Configuration help

### commands/transcribe.md
- Basic transcription implementation
- Step-by-step API flow
- Request/response examples
- Status polling
- Output formatting
- Error handling

### commands/transcribe-advanced.md
- Advanced options & parameters
- Model selection guide
- Language codes
- Output format details
- Speaker diarization
- Processing options
- Performance tips

## Key Concepts

### Models
- **WhisperBase** - Fastest, good accuracy (73M params)
- **WhisperSmall** - Fast, very good (244M params)
- **WhisperMedium** - Medium speed, excellent (769M params)
- **WhisperLargeV3** - Slower, best accuracy (1.5B params)

### Output Formats
- **JSON** - Structured with metadata
- **VTT** - WebVTT subtitles
- **SRT** - SubRip classic format
- **TXT** - Plain text with timestamps
- **CSV** - Spreadsheet format

### Rate Limits
- 5 concurrent requests per API key
- 100 requests per minute
- 5-minute request timeout
- 500 MB file size limit

## Troubleshooting

**API Key not found?**
```bash
export DEAPI_API_KEY=sk_your_key_here
```

**Check balance?**
```bash
curl -s "https://api.deapi.ai/api/v1/client/balance" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

**URL not working?**
- Ensure URL is publicly accessible
- Check media isn't geo-blocked
- Try direct media file instead

## Support

- **API Provider:** https://deapi.ai
- **Documentation:** https://docs.deapi.ai
- **Status Page:** https://status.deapi.ai
- **Support Email:** support@deapi.ai

## Next Steps

1. Follow [SETUP.md](SETUP.md) to install
2. Try your first transcription
3. Explore [commands/transcribe-advanced.md](commands/transcribe-advanced.md) for advanced usage
4. Check [README.md](README.md) for examples & troubleshooting

---

**Last Updated:** April 5, 2026
**Version:** 1.0
**Source:** https://github.com/deapi-ai/claude-code-skills
