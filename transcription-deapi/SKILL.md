---
name: transcription-deapi
description: Transcribe audio and video from URLs using Whisper AI via deAPI. Supports YouTube, X, Twitch, Kick, and media files (mp3, wav, m4a, flac, ogg, mp4, webm, etc)
user-invocable: true
disable-model-invocation: false
---

# Transcription via deAPI

AI-powered media transcription using decentralized GPU network.

## Available Commands

| Command | Use when user wants to... |
|---------|---------------------------|
| `/transcribe` | Transcribe YouTube, Twitch, X, Kick videos or audio files |
| `/transcribe-url` | Transcribe media from any URL |

## Quick Examples

```
/transcribe https://youtube.com/watch?v=...
/transcribe https://x.com/user/status/...
/transcribe https://example.com/audio.mp3
/transcribe /path/to/local/video.mp4
```

## Setup

Requires `DEAPI_API_KEY` environment variable:

```bash
export DEAPI_API_KEY=your_key
```

Get your API key at [deapi.ai](https://deapi.ai) (free $5 credit).

## Supported Formats

**Audio:** `.mp3`, `.wav`, `.m4a`, `.flac`, `.ogg`

**Video:** YouTube, X/Twitter, Twitch, Kick, `.mp4`, `.webm`, `.mkv`, `.mov`, `.avi`

## API Pattern

All transcription requests are async:
1. Submit job → get `request_id`
2. Poll status every 10s until completion
3. When `done` → fetch transcription from result
4. Present to user with timestamps

## Output Features

- Automatic timestamps for all segments
- Speaker identification (where available)
- Confidence scores
- Automatic language detection
- Downloadable transcription file

## Error Handling

| Error | Action |
|-------|--------|
| 401 Unauthorized | Check if `DEAPI_API_KEY` is set correctly |
| 429 Rate Limited | Wait 60s and retry |
| 500 Server Error | Wait 30s and retry once |
| Invalid URL | Ask user to verify the URL format |
| Timeout (>5min) | Inform user, suggest trying shorter content |

## Advanced Options

Pass these flags to customize transcription:

```
--model WhisperLargeV3  # Model variant (default)
--language en            # Force language (auto-detect by default)
--format vtt             # Output format: vtt, srt, txt, json (default: json)
```

## Notes

- Free tier includes 5 USD credit (~2 hours of transcription)
- Paid plans available for higher volume needs
- Transcriptions are cached for 24 hours
- Concurrent requests: up to 5 per API key
- Max file size: 500 MB
