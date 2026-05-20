---
name: transcribe-advanced
description: Advanced transcription with speaker identification, multiple language support, and custom output formats
argument-hint: <url> --model <model> --language <lang> --format <format> --speaker-diarization
---

# Advanced Transcription via deAPI

Transcribe media with advanced options: **$ARGUMENTS**

## Step 1: Parse advanced arguments

Extract from `$ARGUMENTS`:
- `url`: The media URL (required)
- `--model`: Model variant
  - `WhisperBase` (faster, 73M parameters)
  - `WhisperSmall` (medium, 244M parameters)
  - `WhisperMedium` (large, 769M parameters)
  - `WhisperLargeV3` (largest, 1.5B parameters - default, best accuracy)
- `--language`: Language code (e.g., `en`, `es`, `fr`, `de`, `it`, `pt`, `ru`, `zh`, `ja`, `ar`)
- `--format`: Output format
  - `json` (structured with metadata)
  - `vtt` (WebVTT subtitle format)
  - `srt` (SubRip subtitle format)
  - `txt` (plain text)
  - `csv` (comma-separated with timestamps)
- `--speaker-diarization`: Enable speaker identification (if available)
- `--segment-length`: Max segment length in seconds (default: 30)
- `--confidence-threshold`: Minimum confidence score to include (0.0-1.0, default: 0.7)

## Step 2: Determine media type

Analyze URL to categorize:

```
Audio file? → aud2txt endpoint
Video/Stream? → vid2txt endpoint
```

## Step 3: Build request with advanced options

**For video with all options:**
```bash
curl -s -X POST "https://api.deapi.ai/api/v1/client/vid2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "{url}",
    "model": "WhisperLargeV3",
    "language": "auto",
    "include_ts": true,
    "include_confidence": true,
    "diarization": false,
    "output_format": "json"
  }'
```

**For audio with speaker detection:**
```bash
curl -s -X POST "https://api.deapi.ai/api/v1/client/aud2txt" \
  -H "Authorization: Bearer $DEAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "audio_url": "{url}",
    "model": "WhisperLargeV3",
    "language": "auto",
    "include_ts": true,
    "diarization": true,
    "output_format": "json"
  }'
```

## Step 4: Poll with progress tracking

```bash
curl -s "https://api.deapi.ai/api/v1/client/request-status/{request_id}" \
  -H "Authorization: Bearer $DEAPI_API_KEY"
```

Display progress updates:
- Show progress percentage
- Estimated time remaining
- Current operation (downloading, processing, transcribing)

## Step 5: Process and present results

### For JSON format (structured):

```json
{
  "segments": [
    {
      "id": 0,
      "start": 0.0,
      "end": 3.5,
      "text": "Hello, welcome to the podcast.",
      "confidence": 0.95,
      "speaker": "Speaker 1"
    }
  ],
  "metadata": {
    "language": "en",
    "language_confidence": 0.99,
    "duration": 125.3,
    "word_count": 1245
  }
}
```

### For VTT format (subtitles):

```
WEBVTT

00:00:00.000 --> 00:00:03.500
Hello, welcome to the podcast.

00:00:03.500 --> 00:00:07.200
Today we're discussing AI transcription.
```

### For SRT format (classic subtitles):

```
1
00:00:00,000 --> 00:00:03,500
Hello, welcome to the podcast.

2
00:00:03,500 --> 00:00:07,200
Today we're discussing AI transcription.
```

## Step 6: Present intelligently based on format

**JSON:** Display as organized segments with metadata, confidence scores, and speaker info if available

**VTT/SRT:** Display as formatted subtitles with clear timing, offer to download as file

**TXT:** Display as plain transcript with optional timestamps

**CSV:** Show as table with columns (timestamp, speaker, text, confidence)

## Step 7: Advanced processing options

Offer post-processing:

1. **Summarization:** Extract key points and main topics
2. **Speaker identification:** Show who spoke when (if diarization enabled)
3. **Keyword extraction:** Find important terms and concepts
4. **Scene detection:** Identify natural breaks and topics
5. **Export options:** Download in multiple formats
6. **Search:** Find specific topics or keywords in transcript
7. **Highlights:** Generate clips or excerpts

## Error handling

| Error | Action |
|-------|--------|
| 401 Unauthorized | Verify API key is set: `echo $DEAPI_API_KEY` |
| 429 Rate Limited | Wait 60-120s before retry (API throttled) |
| 500 Internal Server Error | Retry after 30s |
| 503 Service Unavailable | Service down, suggest retry in 5 minutes |
| Invalid model | List available models and ask user to choose |
| Unsupported language | Show supported language list |
| Invalid format | List available formats (json, vtt, srt, txt, csv) |
| Timeout | Media too long or network issue, suggest shorter segment |
| Media unreachable | Verify URL is public and media is accessible |

## Tips for best results

1. **Model choice:**
   - `WhisperBase` for speed (5-10 min transcription)
   - `WhisperLargeV3` for accuracy (15-30 min transcription)

2. **Language handling:**
   - Auto-detection works 95% of the time
   - Force language only for ambiguous audio

3. **Speaker detection:**
   - Works best with 2-4 distinct speakers
   - Requires clear audio quality
   - May need post-processing for accuracy

4. **Format selection:**
   - Use JSON for programmatic processing
   - Use VTT/SRT for video editing
   - Use TXT for reading/searching
   - Use CSV for data analysis

5. **Performance:**
   - Concurrent limit: 5 jobs per API key
   - Large files queue automatically
   - Check request status for progress

## Pricing guide

Based on deAPI free tier ($5 credit):
- 1 minute transcription ~$0.001-0.005
- 1 hour transcription ~$0.06-0.30
- Free tier covers 1-10 hours depending on model/audio quality
