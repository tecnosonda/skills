# Transcription Skill for Claude Code

AI-powered audio and video transcription using deAPI and OpenAI Whisper.

## Quick Start

### 1. Get API Key

Visit [deapi.ai](https://deapi.ai) and sign up for free:
- Free tier includes $5 USD credit (~2 hours of transcription)
- No credit card required for free tier
- Instant API key generation

### 2. Set Environment Variable

```bash
export DEAPI_API_KEY=your_api_key_here
```

Or add to your shell profile (`.bashrc`, `.zshrc`, etc):
```bash
echo 'export DEAPI_API_KEY=your_api_key_here' >> ~/.bashrc
```

### 3. Use in Claude Code

```
/transcribe https://youtube.com/watch?v=...
/transcribe https://example.com/audio.mp3
/transcribe-advanced https://x.com/user/status/... --language en --format vtt
```

## Available Commands

### `/transcribe`
Basic transcription for any media URL:
- YouTube videos
- Twitter/X videos and spaces
- Twitch VODs
- Audio files (MP3, WAV, FLAC, etc)
- Video files (MP4, WebM, etc)

**Usage:**
```
/transcribe <url>
```

### `/transcribe-advanced`
Advanced transcription with options:
- Model selection
- Language forcing
- Output format options (VTT, SRT, JSON, TXT, CSV)
- Speaker diarization
- Confidence filtering

**Usage:**
```
/transcribe-advanced <url> --model WhisperLargeV3 --language en --format vtt
```

## Supported Formats

### Audio
- MP3
- WAV
- M4A
- FLAC
- OGG
- AAC

### Video
- MP4
- WebM
- MKV
- MOV
- AVI
- 3GP

### Platforms
- YouTube (videos, shorts, live streams)
- Twitter/X (tweets, spaces, clips)
- Twitch (VODs, clips, streams)
- Kick (streams, replays)
- Vimeo
- Dailymotion
- Rumble
- Generic HTTP/HTTPS URLs

## Models Available

### WhisperBase
- **Speed:** Fastest (5-10 minutes per hour of audio)
- **Accuracy:** Good (95%+)
- **Parameters:** 73M
- **Best for:** Quick transcriptions, non-critical content

### WhisperSmall
- **Speed:** Fast (8-15 minutes per hour)
- **Accuracy:** Very good (96-97%)
- **Parameters:** 244M
- **Best for:** Balanced speed/accuracy needs

### WhisperMedium
- **Speed:** Medium (12-20 minutes per hour)
- **Accuracy:** Excellent (97-98%)
- **Parameters:** 769M
- **Best for:** Professional transcriptions, accented speech

### WhisperLargeV3 (Default)
- **Speed:** Slower (15-30 minutes per hour)
- **Accuracy:** Best (98-99%)
- **Parameters:** 1.5B
- **Best for:** Critical work, technical content, multiple accents

## Output Formats

### JSON
Structured format with metadata, confidence scores, and segments.

```json
{
  "segments": [
    {
      "id": 0,
      "start": 0.0,
      "end": 3.5,
      "text": "Hello world",
      "confidence": 0.95
    }
  ],
  "language": "en",
  "duration": 125.3
}
```

### VTT (WebVTT)
Standard subtitle format for video players.

```
WEBVTT

00:00:00.000 --> 00:00:03.500
Hello world

00:00:03.500 --> 00:00:07.000
How are you?
```

### SRT (SubRip)
Classic subtitle format, compatible with most video software.

```
1
00:00:00,000 --> 00:00:03,500
Hello world

2
00:00:03,500 --> 00:00:07,000
How are you?
```

### TXT (Plain Text)
Simple text transcription with optional timestamps.

```
[00:00] Hello world
[00:03] How are you?
```

### CSV
Tabular format for spreadsheet analysis.

```
timestamp,speaker,text,confidence
00:00:00,Speaker 1,Hello world,0.95
00:00:03,Speaker 2,How are you?,0.93
```

## Supported Languages

Whisper supports 99+ languages. Common ones:

- **English:** en (en-US, en-GB, etc.)
- **Spanish:** es
- **French:** fr
- **German:** de
- **Italian:** it
- **Portuguese:** pt (pt-BR, pt-PT)
- **Russian:** ru
- **Chinese:** zh (Simplified), zh-TW (Traditional)
- **Japanese:** ja
- **Korean:** ko
- **Arabic:** ar
- **Hindi:** hi
- **Thai:** th
- **Vietnamese:** vi
- **Polish:** pl
- **Dutch:** nl
- **Greek:** el
- **Turkish:** tr
- **Swedish:** sv
- **Danish:** da
- **Norwegian:** no
- **Finnish:** fi

For auto-detection, leave `--language` unspecified.

## Pricing

### deAPI Free Tier ($5 credit)
- Approximately covers:
  - 2-5 hours of standard audio transcription
  - 10-20 hours if using WhisperBase
  - 1-2 hours if using WhisperLargeV3

### deAPI Paid Tiers
After free credit:
- **Basic:** ~$0.0005 per minute (very affordable)
- **Pro:** Bulk pricing available
- **Enterprise:** Custom pricing

## API Rate Limits

- **Concurrent requests:** 5 per API key
- **Rate limit:** 100 requests per minute
- **Request timeout:** 5 minutes (auto-queues)
- **File size limit:** 500 MB

## Troubleshooting

### API Key Issues
```bash
# Check if API key is set
echo $DEAPI_API_KEY

# If empty, set it
export DEAPI_API_KEY=sk_...

# Verify it works
curl -s -H "Authorization: Bearer $DEAPI_API_KEY" \
  https://api.deapi.ai/api/v1/client/balance
```

### URL Access Issues
- URL must be publicly accessible
- Check if media requires authentication
- Some platforms block automated access (use video file instead)

### Long Processing Times
- Large files (>1GB) may take 30+ minutes
- Use WhisperBase for faster results
- Check request status for progress: `/transcribe <url> --status`

### Quality Issues
- Ensure audio is clear and not heavily compressed
- Check language detection: force language if needed
- Try WhisperLargeV3 for better accuracy
- Reduce background noise before transcription

## Examples

### YouTube Video
```
/transcribe https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

### Twitter Space
```
/transcribe https://twitter.com/i/spaces/1BRJjZaONkqxw
```

### Audio File
```
/transcribe https://example.com/podcast.mp3
```

### With Specific Language
```
/transcribe-advanced https://youtube.com/watch?v=... --language es --format srt
```

### For Video Subtitles
```
/transcribe-advanced https://example.com/video.mp4 --format vtt
```

### With Speaker Identification
```
/transcribe-advanced https://example.com/interview.mp3 --model WhisperLargeV3 --format json
```

## Advanced Usage

### Polling Status Manually
```bash
REQUEST_ID="req_abc123..."
curl -s "https://api.deapi.ai/api/v1/client/request-status/$REQUEST_ID" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

### Check Account Balance
```bash
curl -s "https://api.deapi.ai/api/v1/client/balance" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

### Direct API Call
```bash
# For video
curl -s -X POST "https://api.deapi.ai/api/v1/client/vid2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://example.com/video.mp4",
    "model": "WhisperLargeV3",
    "language": "auto"
  }'

# For audio
curl -s -X POST "https://api.deapi.ai/api/v1/client/aud2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "audio_url": "https://example.com/audio.mp3",
    "model": "WhisperLargeV3",
    "language": "auto"
  }'
```

## Resources

- **deAPI Docs:** https://docs.deapi.ai
- **Whisper Models:** https://github.com/openai/whisper
- **API Status:** https://status.deapi.ai
- **Support:** https://deapi.ai/support

## License

This skill is provided as-is for use with Claude Code. deAPI has its own terms of service and pricing.

## Credits

- **Transcription Engine:** OpenAI Whisper
- **API Provider:** deAPI
- **Claude Code Integration:** Anthropic
