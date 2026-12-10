# Gemini image generation

[Official image-generation guide](https://ai.google.dev/gemini-api/docs/image-generation) · [Gemini model catalog](https://ai.google.dev/gemini-api/docs/models)

Gemini's native image-generation capability is branded Nano Banana. It supports creating and editing images through conversational input. Since December 8, 2026, the latest generally available high-efficiency model is **Gemini Nano Banana 3** (`gemini-nano-banana-3`), on the paid tier only. Nano Banana 2.1 (`gemini-nano-banana-2.1`) remains available without an announced shutdown date; the earlier Nano Banana 2 (`gemini-3.1-flash-image`) is deprecated. Nano Banana Pro and other tiers are separate: compare reference composition, editing, text rendering, and output resolutions for the exact model.

With a compatible `google-genai` Python package and `GEMINI_API_KEY` configured, the documented Interactions API exposes generated image data directly:

```python
import base64
from pathlib import Path
from google import genai

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="Create an editorial illustration of a blue notebook and a pencil.",
)
if interaction.output_image is None:
    raise RuntimeError("The response did not contain an image.")
Path("notebook.png").write_bytes(
    base64.b64decode(interaction.output_image.data)
)
```

The [Nano Banana 2.1 model guide](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-2.1) documents multi-turn editing, up to **14 reference images**, and 1K–4K output. Do not assume an older model's supported controls, cost, or generation consistency carry over unchanged; compare on matching production examples.

For image editing, provide the source image as an image part together with instructions. Preserve the original artifact and the conversation state required by the chosen interface.

The `output_image` convenience property exposes the last generated image; interleaved text-and-image responses require inspecting the full output structure. Generated images include SynthID provenance. Neither provenance marking nor a visually polished result establishes the truth of depicted facts.

For a campaign workflow, compare a clean generation with a later background-only edit and a multi-reference composition. Evaluate subject consistency and lettering separately. A general Gemini model's ability to understand images does not establish that it can generate them; select a documented image model explicitly.

## Structured image editing and output artifacts

The [Nano Banana 3 model guide](https://aistudio.google.com/docs/models/gemini-nano-banana-3) documents image output up to 8K, RGBA PNG generation and alpha-preserving edits. It can return three to six raster layers covering the source canvas, cut out objects, or generate layered SVG with editable text/groups and a flattened preview. Hard-mask editing preserves pixels outside the supplied white mask. Direct upsampling has its own image task; generated maps of segmentation, depth and normals are model estimates, not measured scene geometry.

In Interactions, request transparent output with `response_format.background: "transparent"` in the supported image response format. The separate `generation_config.image_config.task` selects operations such as `upscale` or `svg_layering`; Generate Content uses different field names. Consult the [image generation guide](https://aistudio.google.com/docs/image-generation) for each task's request structure. For multi-output calls, iterate typed output items, preserve each layer's dimensions and alpha channel, verify MIME types, and sanitize SVG before displaying it in a trusted web origin. The convenience last-image property in the minimal example is not enough for layered outputs. Check resolution-dependent output costs and validate edits against the original before publishing.
