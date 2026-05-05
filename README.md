# Scribe Realtime — Japanese Reader

A single-file webpage that streams live speech through ElevenLabs Scribe v2 Realtime and renders the transcript as plain Japanese text, so the [Migaku](https://migaku.com/) browser extension (desktop) or Migaku EA in-app reader (iOS) can attach furigana, hover-lookup, and SRS card creation on top.

No backend. The whole tool is one HTML file (`scribe-realtime.html`).

## How it works

1. You enter your ElevenLabs API key once per tab. It lives only in `sessionStorage` and is forgotten when the tab closes.
2. The page POSTs to `https://api.elevenlabs.io/v1/single-use-token/realtime_scribe` to mint a 15-minute single-use token. Browsers can't set the `xi-api-key` header on a WebSocket, so this token is what the WS uses for auth.
3. The page connects to `wss://api.elevenlabs.io/v1/speech-to-text/realtime?model_id=scribe_v2_realtime&token=…&language_code=ja&commit_strategy=vad`.
4. Mic audio is captured via `getUserMedia`, downsampled to 16 kHz mono PCM16 in an `AudioWorklet`, base64-encoded, and sent as `input_audio_chunk` JSON messages.
5. `partial_transcript` updates a single greyed `<p class="interim">`. `committed_transcript` appends to plain `<p>` elements that Migaku can parse.

## Required API key permissions

- Speech to Text → Access
- Models → Access
- User → Read

## Usage

### Desktop

```bash
python3 -m http.server 8765
# then open http://localhost:8765/scribe-realtime.html
```

`file://` will hit CORS on the token endpoint; use a local server or GitHub Pages.

### iOS / iPadOS via Migaku EA

Open the GitHub Pages URL inside Migaku EA's web reader. If the in-app webview blocks the mic, open the same URL in Safari first to grant the mic permission, then return to Migaku.

The page asks for a screen wake lock when recording starts so the iOS lock screen doesn't tear down the audio session mid-sentence. The wake lock isn't supported in every WebView; if it fails the page just keeps going without it.

## Features

- Live VAD-based commit
- Auto-reconnect with exponential backoff and a small audio buffer so a few seconds of speech survive a dropped socket
- Append-only paragraphs (≤600 chars or 30 s before a new `<p>`) so Migaku's parser sees stable text
- `Copy` button for the whole transcript, `Save` button to download as `.txt`
- Session timer + hard `Stop` button for cost awareness
- `beforeunload` guard if you have an unsaved transcript or are still recording

## Privacy

The API key is never written to disk. It lives in `sessionStorage` for the life of the tab and is sent only to ElevenLabs to fetch a single-use token. Closing the tab or pressing **Forget key** clears it.

## Files

- `scribe-realtime.html` — the whole app
- `README.md` — this file
