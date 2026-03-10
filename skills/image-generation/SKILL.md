---
name: image-generation
description: Generate images using the Gemini API via the gen-image CLI. Use for creating memes, illustrations, presentation visuals, or any image from a text prompt. Supports meme-style top/bottom text overlay.
---

# Image Generation

Generate images from text prompts using `gen-image`, a CLI wrapper around the Gemini image generation API.

## Requirements

- `GEMINI_API_KEY` or `GOOGLE_API_KEY` set in your environment
- `gen-image` in PATH (from `~/Code/gen-image/bin/gen-image`)
- `Pillow` installed for meme text overlay: `pip3 install Pillow`

## Quick Reference

**Basic image:**
```bash
gen-image --prompt "a cat on a beach at sunset" --output ./cat.png
```

**Meme with top/bottom text:**
```bash
gen-image \
  --prompt "Renaissance master craftsman chiseling a PowerPoint slide, oil painting" \
  --top "NORMAL PEOPLE: USE TEMPLATES" \
  --bottom "OSWALD YEO: HAND-CARVES EVERY SLIDE" \
  --output /tmp/meme.png
```

**Wide format (16:9):**
```bash
gen-image --prompt "..." --width 1280 --height 720 --output ./wide.png
```

## Flags

| Flag | Description | Default |
|------|-------------|---------|
| `--prompt` | Image generation prompt (required) | — |
| `--output` | Output file path | `/tmp/gen-image-output.png` |
| `--width` | Width hint | `1024` |
| `--height` | Height hint | `1024` |
| `--top` | Meme top text (Impact font, white + black stroke) | — |
| `--bottom` | Meme bottom text | — |

## Output

JSON on stdout:
```json
{"success": true, "output": "/tmp/meme.png", "bytes": 1563632}
```

Errors go to stderr:
```json
{"error": true, "message": "GEMINI_API_KEY environment variable not set"}
```

## Workflow: Generate and Send via Lark

```bash
# 1. Generate
gen-image --prompt "..." --top "TOP" --bottom "BOTTOM" --output /tmp/img.png

# 2. Send to Lark chat
lark msg send --to oc_xxx --image /tmp/img.png

# 3. Or send to a user
lark msg send --to user@example.com --image /tmp/img.png
```

## Tips

- Be descriptive in the prompt: lighting, style (oil painting, photorealistic, cartoon), mood, composition
- For memes, describe the scene in `--prompt` and put the actual text in `--top`/`--bottom`
- The model is `gemini-2.0-flash-exp-image-generation` — good at photorealistic and artistic styles
- Aspect ratio is hinted via prompt text when `--width`/`--height` differ from 1024x1024
