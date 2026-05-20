---
name: transcribe
description: Transcribes video/audio from URLs (YouTube, X, Twitch, Kick, mp3, mp4, wav, etc) using Whisper AI
argument-hint: <url> [--model WhisperLargeV3] [--language auto]
---

# Transcription via deAPI

Transcribe media from URL: **$ARGUMENTS**

## Step 1: Determine endpoint

Analyze the URL to determine which endpoint to use:

| URL type | Endpoint |
|----------|----------|
| `.mp3`, `.wav`, `.m4a`, `.flac`, `.ogg` | `aud2txt` |
| YouTube, X/Twitter, Twitch, Kick, `.mp4`, `.webm`, `.mkv`, `.mov`, `.avi` | `vid2txt` |

## Step 2: Parse arguments

Extract from `$ARGUMENTS`:
- `url`: The media URL (required)
- `--model`: Model variant (default: `WhisperLargeV3`)
- `--language`: Force language code, e.g., `en`, `es`, `fr` (default: auto-detect)
- `--format`: Output format: `vtt`, `srt`, `txt`, `json` (default: `json`)
- `--include_ts`: Include timestamps (default: true)

## Step 3: Send request

**For audio files:**
```bash
curl -s -X POST "https://api.deapi.ai/api/v1/client/aud2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "audio_url": "{url}",
    "include_ts": true,
    "model": "WhisperLargeV3",
    "language": "auto"
  }'
```

**For video/streaming platforms:**
```bash
curl -s -X POST "https://api.deapi.ai/api/v1/client/vid2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "{url}",
    "include_ts": true,
    "model": "WhisperLargeV3",
    "language": "auto"
  }'
```

**Response:**
```json
{
  "request_id": "req_abc123...",
  "status": "processing",
  "created_at": "2024-04-05T12:00:00Z"
}
```

## Step 4: Poll status (feedback loop)

Extract `request_id` from response, then poll every 10 seconds:

```bash
curl -s "https://api.deapi.ai/api/v1/client/request-status/{request_id}" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

**Status response:**
```json
{
  "request_id": "req_abc123...",
  "status": "processing",
  "progress": 45,
  "estimated_time_remaining": 120
}
```

**Status handling:**
- `processing` → wait 10s, poll again (show progress to user)
- `done` → proceed to Step 5
- `failed` → report error message to user, STOP
- `error` → report specific error to user, STOP

## Step 5: Fetch and present result

When `status = "done"`:

```bash
curl -s "{result_url}" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

**Result format (JSON):**
```json
{
  "segments": [
    {
      "id": 0,
      "start": 0.0,
      "end": 3.5,
      "text": "Hello, welcome to the podcast.",
      "confidence": 0.95
    },
    {
      "id": 1,
      "start": 3.5,
      "end": 7.2,
      "text": "Today we're discussing AI transcription.",
      "confidence": 0.92
    }
  ],
  "language": "en",
  "duration": 125.3
}
```

### Present to user:

1. **Display full transcription** with timestamps formatted as:
   ```
   [00:00] Hello, welcome to the podcast.
   [00:03] Today we're discussing AI transcription.
   ```

2. **Show metadata:**
   - Detected language
   - Total duration
   - Confidence score (if available)

3. **Offer options:**
   - Download as text file
   - Export as SRT/VTT for subtitle format
   - Summarize main points
   - Search/find specific topics

## Step 6: Offer follow-ups

Ask user:
- "Would you like me to summarize the main points?"
- "Should I extract specific topics or timestamps?"
- "Would you like this saved as a subtitle file?"
- "Would you like me to create chapters from this?"

## Error handling

| Error | Action |
|-------|--------|
| 401 Unauthorized | Check if `$DEAPI_API_KEY` is set correctly |
| 429 Rate Limited | Wait 60s and retry |
| 500 Server Error | Wait 30s and retry once |
| 503 Service Unavailable | Service temporarily down, retry in 5 minutes |
| Invalid URL | Ask user to verify the URL format and that media is publicly accessible |
| Timeout (>5min) | Inform user transcription is taking longer than expected, can still proceed with polling |
| Unsupported format | List supported formats and ask user to try a different file |
| Empty/silent media | Inform user that no speech was detected in the media |

## Supported Platforms & Services

| Platform | Support | Notes |
|----------|---------|-------|
| YouTube | Yes | Works with public videos, live streams, and playlists |
| Twitter/X | Yes | Videos, spaces, and clips |
| TikTok | Limited | Through video file if user provides download link |
| Twitch | Yes | VODs and clips |
| Kick | Yes | Streams and replays |
| Vimeo | Yes | Public videos |
| Dailymotion | Yes | Public videos |
| Rumble | Yes | Public videos |
| Spotify | No | Use audio file instead |
| Generic HTTP/HTTPS | Yes | Any direct media URL (mp3, mp4, wav, etc.) |

## Tips for best results

1. **Public media:** Transcription requires publicly accessible media
2. **Audio quality:** Clearer audio produces better transcriptions
3. **Language:** Auto-detection works best, but forcing language can improve accuracy
4. **Duration:** Shorter segments (under 60 minutes) process faster
5. **Format:** MP3/WAV for audio, MP4/WebM for video work best
