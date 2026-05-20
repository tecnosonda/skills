# Setup Guide - Transcription Skill

## Installation

The skill is already installed at:
```
/sessions/loving-optimistic-faraday/mnt/Skills/transcription-deapi/
```

## Prerequisites

1. **API Key** - Required to use transcription services
2. **Environment Variable** - Must be set before running commands

## Step 1: Get Your deAPI Key

1. Go to https://deapi.ai
2. Click "Sign Up" (free)
3. Create account with email
4. Generate API key from dashboard
5. Copy the key (looks like: `sk_...`)

Free tier includes $5 USD credit (~2 hours of transcription).

## Step 2: Set Environment Variable

Choose one method:

### Method A: Temporary (current terminal only)
```bash
export DEAPI_API_KEY=sk_your_key_here
```

### Method B: Permanent (all new terminals)

**For Bash:**
```bash
echo 'export DEAPI_API_KEY=sk_your_key_here' >> ~/.bashrc
source ~/.bashrc
```

**For Zsh:**
```bash
echo 'export DEAPI_API_KEY=sk_your_key_here' >> ~/.zshrc
source ~/.zshrc
```

**For Fish:**
```bash
set -Ux DEAPI_API_KEY sk_your_key_here
```

### Method C: In Claude Code Session
```bash
export DEAPI_API_KEY=sk_your_key_here
# Then use transcription commands
/transcribe https://youtube.com/watch?v=...
```

## Step 3: Verify Setup

Test your API key:
```bash
curl -s "https://api.deapi.ai/api/v1/client/balance" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

Expected response:
```json
{
  "balance": 5.00,
  "currency": "USD",
  "credits_used": 0.15
}
```

## Step 4: First Transcription

Try your first transcription:
```
/transcribe https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

Or provide an audio file URL:
```
/transcribe https://example.com/podcast.mp3
```

## Available Commands

Once set up, you have access to:

### `/transcribe <url>`
Basic transcription for any media:
- YouTube videos
- Audio files
- Social media content
- Video files

**Example:**
```
/transcribe https://youtube.com/watch?v=...
```

### `/transcribe-advanced <url> [options]`
Advanced transcription with customization:
- `--model` - Choose Whisper model (Base, Small, Medium, LargeV3)
- `--language` - Force specific language
- `--format` - Output format (json, vtt, srt, txt, csv)

**Example:**
```
/transcribe-advanced https://youtube.com/watch?v=... --language es --format vtt
```

## Troubleshooting

### API Key Not Found
```bash
# Check if variable is set
echo $DEAPI_API_KEY

# If empty, set it again
export DEAPI_API_KEY=sk_your_key_here

# Verify it's set
curl -s "https://api.deapi.ai/api/v1/client/balance" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

### Permission Issues
If you see permission errors, ensure the skill directory is readable:
```bash
ls -la /sessions/loving-optimistic-faraday/mnt/Skills/transcription-deapi/
```

### Rate Limiting
If you hit rate limits (429 error):
- Wait 60 seconds
- Check your concurrent request limit (max 5)
- Consider upgrading plan if needed

## Configuration Files

The skill consists of:
- **SKILL.md** - Main skill definition and metadata
- **README.md** - Comprehensive documentation
- **commands/transcribe.md** - Basic transcription command
- **commands/transcribe-advanced.md** - Advanced transcription options
- **SETUP.md** - This file

## Next Steps

1. Set your API key (see Step 2 above)
2. Verify setup (see Step 3 above)
3. Try first transcription (see Step 4 above)
4. Read README.md for advanced usage
5. Explore commands/transcribe-advanced.md for options

## Support

### For deAPI Issues
- Website: https://deapi.ai
- Docs: https://docs.deapi.ai
- Support: https://deapi.ai/support

### For Skill Issues
- Check that DEAPI_API_KEY is set
- Verify API key is valid
- Check media URL is publicly accessible
- Review logs for error details

## Free Tier Limits

- **Credit:** $5.00 USD
- **Transcription capacity:** 2-5 hours (depending on model)
- **Concurrent requests:** 5
- **Rate limit:** 100 requests/minute
- **File size:** Up to 500 MB

## Tips for Best Results

1. **Use WhisperLargeV3** for accuracy (default)
2. **Use WhisperBase** if speed is critical
3. **Force language** if auto-detection fails
4. **Ensure clear audio** for better results
5. **Check public access** before transcribing
6. **Monitor credit usage** with balance checks

Happy transcribing!
