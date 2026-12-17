# Media models

**Media models** generate or transform images, video, audio, and speech. Describe them by input and output modality, then by the conditions they can preserve. A text-to-image model and an image-editing model may share a family name while exposing different controls and failure modes.

The main visual capabilities are:

- **Text-to-image:** create an image from a description.
- **Image-to-image:** transform an existing image or use references to guide a new image.
- **Text-to-video:** create a moving sequence from a description.
- **Image-to-video:** use a supplied image as a frame or visual reference for motion.
- **Video-to-video:** transform an existing sequence while preserving some temporal structure.

Speech synthesis, transcription, and speech-to-speech interaction add audio-specific concerns such as turn timing, speaker identity, and interruption. They should not be inferred from a model's visual capabilities.

For example, a product campaign pipeline can create a still image, obtain approval, animate it, and produce alternative crops. Each stage needs its own source artifact and output version. A language-model response claiming an image exists is not an image artifact.

Represent expensive media work as a job with a request, status, output location, and failure state. Persist returned files before temporary download links expire. Evaluate adherence, edit preservation, temporal consistency, and usable output separately from aesthetic preference. [Diffusers' pipeline documentation](https://huggingface.co/docs/diffusers/using-diffusers/conditional_image_generation) illustrates how model components and generation controls participate in the result.

## Interactive world generation

A world model can generate a continuous audiovisual stream responding to live control events, rather than rendering a fixed clip for later playback. [Google Genie 4](https://aistudio.google.com/docs/genie) became generally available November 19, 2026 on the paid-tier Interactions API (`v1beta`). Its output is steerable 16:9 video at 24 fps with synchronized stereo audio. Start an interaction on the backend, mint a scoped session token for the browser, connect over WebRTC or WebSocket, initialize the world using text or a reference image, and send movement or text events. The official SDK guide requires explicit `session.complete()` to stop server generation and billing; closing a local connection alone may leave it running. Evaluate control latency, temporal consistency and resource lifetime separately from visual quality. Generated visual state is not automatically a durable scene graph or deterministic simulation.

## Streaming music generation

Live music generation produces an evolving audio stream in response to controls, unlike ordinary prompt-to-audio generation of a finite artifact. Google's [December 8, 2026 deprecation notice](https://aistudio.google.com/docs/changelog#12-08-2026) announced the retirement of `lyria-realtime-exp` and the Live Music API (`BidiGenerateMusic`), completed December 15, 2026. SDK integrations using `live.music.connect` must remove or disable that path; REST and WebSocket calls now fail rather than redirect. The [Lyria music-generation guide](https://aistudio.google.com/docs/music-generation) describes non-realtime alternatives, but there is no direct streaming substitute in the Gemini API. Applications must not silently replace an interactive performance with offline generation.

[Google Lyria 4](https://aistudio.google.com/docs/models/lyria-4) became GA on December 15 for paid API requests. It generates finite stereo songs with optional uncompressed WAV, accepts instrumental references, and supports multi-turn track and stem edits. These operations are billed per request including edits; retain the interaction ID or the documented Generate Content thought signature for continuation. It is not a replacement for continuous live generation. Preserve source rights, generated-file provenance and distinct edit versions; see the [music guide](https://aistudio.google.com/docs/music-generation).
