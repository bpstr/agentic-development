# Gemini Live API

Official documentation: [Gemini model catalog](https://ai.google.dev/gemini-api/docs/models), [Live API overview](https://ai.google.dev/gemini-api/docs/live-api), [GenAI SDK tutorial](https://ai.google.dev/gemini-api/docs/live-api/get-started-sdk), and [ephemeral tokens](https://ai.google.dev/gemini-api/docs/live-api/ephemeral-tokens). Canonical Python SDK: [googleapis/python-genai](https://github.com/googleapis/python-genai).

Gemini Live provides a bidirectional realtime session for audio, text, and supported visual input with spoken output. It supports conversational capabilities such as interruptions, transcripts, and tool use.

**Gemini 4 Live** (`gemini-4-live`, released December 2, 2026) combines fast dialogue and background reasoning in one model; the earlier Gemini 3.8 Live and Gemini 3.8 Live Extended Thinking endpoints distinguished those modes. Omit `thinking_level` or use `MINIMAL` for low-latency dialogue; use `LOW`, `MEDIUM`, or `HIGH` for deeper reasoning. `thinkingBudget` and `XHIGH` are not supported. See [Live thinking](https://aistudio.google.com/docs/live-api/thinking). Gemini 4 Live Translate is a separate speech-translation endpoint. Speech recognition and synthesis are also exposed as separate model surfaces: **Gemini Transcribe 1** / **Gemini Transcribe Live 1** for STT and **Gemini 3.8 Flash TTS** / **Gemini 3.8 Flash-Lite TTS** for speech generation. Verify exact identifiers, preview status, and lifecycle state in the catalog before deployment.

## Camera and voice in the same session

The [Live capabilities guide](https://ai.google.dev/gemini-api/docs/live-api/capabilities) documents audiovisual input, not just a consumer-app camera feature. The examples use the `v1beta` API version; check model and API release status independently. [Bidirectional WebSockets](https://ai.google.dev/gemini-api/docs/live-api/get-started-websocket) carry microphone audio, text, and camera or screen frames while the session returns audio.

Video is submitted as individual JPEG/PNG images, currently at most one frame per second. Native audio input is little-endian 16-bit PCM at 16 kHz; output is PCM at 24 kHz. This scoped Python SDK excerpt assumes an already connected Live session and already encoded capture data; it does not implement capture, scheduling, or playback:

```python
from typing import Any
from google.genai import types

async def send_microphone_chunk(session: Any, pcm16: bytes) -> None:
    await session.send_realtime_input(
        audio=types.Blob(data=pcm16, mime_type="audio/pcm;rate=16000")
    )

async def send_camera_frame(session: Any, jpeg: bytes) -> None:
    await session.send_realtime_input(
        video=types.Blob(data=jpeg, mime_type="image/jpeg")
    )
```

Run audio capture, frame sampling, and response consumption independently, as illustrated by the [official live-audio/video example](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_started_LiveAPI.py). Bound queues instead of letting video processing delay microphone delivery. Recheck the capability guide's session limits and resumption/compression options for the deployed model.

A sampled camera stream is not full-frame-rate perception. Preserve capture timestamps in application records, discard superseded frames, and test questions about changing scenes rather than only static images. This is live **understanding** with spoken output, not generated video; [video-file understanding](../../../knowledge/multimodal/video-understanding.md) is another integration path.

## Integration boundaries

Gemini Live is a model/session capability, not the browser interface itself. An application still owns:

- microphone, camera, and screen-capture permissions;
- playback and visible session state;
- ephemeral credential issuance for direct client connections;
- private tool authorization and execution;
- persistence of transcripts, task results, and audit records;
- reconnect and cancellation behavior.

Permanent API keys should not be shipped to a browser. Google documents ephemeral tokens for client-side Live connections.

When a function call arrives, execute only a validated authorized handler and correlate the response to the correct call. Generated or transcribed content is not proof that a business mutation committed.

Test audio capture, codec/sample-rate conversion, output buffering, interruptions, and recovery under real network conditions. See [voice models](../voice-models.md) and [voice turn-taking](../../../../interfaces/voice/voice-turn-taking.md).

## Gemini 4 Live session migration

The [December 2 release notes](https://aistudio.google.com/docs/changelog) and [capability comparison](https://aistudio.google.com/docs/live-api/capabilities#model-comparison) document important differences from 3.8. A single server event can carry several parts; process all of them. In deeper-thinking modes, track `server_content.interaction_status` (IN_PROGRESS or IDLE) instead of assuming every `turnComplete` marks the end of background work. Only non-blocking function calling is supported in those modes; function-response scheduling is not. In MINIMAL/default mode both blocking and non-blocking tools are supported. Validate these modes separately.

[Proactive video](https://aistudio.google.com/docs/live-api/capabilities#proactive-video) can initiate spoken assistance from camera or screen changes without a new spoken question. It is off by default, requires proactive audio and a compatible turn-coverage setting, and increases token use as frame frequency rises. The one-frame-per-second limit still applies. Let the user opt into unsolicited commentary, expose capture state, and distinguish scene-triggered speech from authorization to act.

[Mid-session context updates](https://aistudio.google.com/docs/live-api/session-management#context-updates) allow replacing instructions or the active tool set without reconnecting. In the Python SDK, `await session.send_context_update(system_instruction="Use concise answers.")` updates the instruction; `await session.send_context_update(tools=[])` clears the tool set. Treat tool-set changes as versioned configuration, not revocation of already dispatched work; the backend still enforces current permissions. Use the current SDK and verify the feature against the deployed model. Custom voice replication is restricted to Tier 3 projects; designed voices are not supported by this model.

## Live Interactions and duplex sessions

The [December 16, 2026 release](https://aistudio.google.com/docs/changelog#12-16-2026) introduces `gemini-live-1` (GA on free and paid tiers), supported on both BidiGenerateContent WebSocket and the new [Live Interactions API](https://aistudio.google.com/docs/live-api/live-interactions), which offers WebRTC and WebSocket. Existing `gemini-4-live` remains active without an announced shutdown date. The new transport uses interaction-scoped ephemeral tokens; do not substitute the older BidiGenerateContent session schema without checking the new guide.

`gemini-live-duplex-1` is available through Live Interactions `v1beta` only, with one continuous timeline for listening, speaking and asynchronous reasoning, including interruptions and sampled camera/screen video. It has tier-specific concurrent-session caps and is not intended for always-on use. The camera limit remains 1 FPS. Treat its continuous speech and reasoning as separate from completed tool work; maintain explicit client capture indicators, correlation IDs, action authorization and reconnect tests. See [duplex](https://aistudio.google.com/docs/live-api/duplex).
