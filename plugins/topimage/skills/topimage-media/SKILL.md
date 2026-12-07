---
name: topimage-media
description: Generate AI videos (SD2.5 / SD2.0 480P, 720P, 1080P, 4K) and images with Topimage (opaigc.com) MCP tools, check live model quotes and balance, and reuse generated clips as reference videos or frames.
---

# Topimage Media Generation Workflow

Use the connected `topimage` MCP server whenever the user asks to generate videos, generate/edit images, inspect available Topimage models or pricing, check balance, or reuse a previous generation as a reference.

## Recommended Steps

1. **Pick the right model & quote accurately**
   - If the user does not specify an exact model ID, call `list_models` (with `category: "video"` or `"image"`) to see the user's enabled models and live pricing.
   - Common video defaults:
     - Fast / draft: `官转SD2.5-30图版-480P`
     - Balanced daily use: `官转SD2.5-30图版-720P` or `官转SD2.0-满血9图版-短剧专用-720P`
     - High quality / commercial: `官转SD2.5-30图版-1080P` or `官转SD2.5-30图版-4K`

2. **Submit generation cleanly**
   - For videos, call `generate_video` with a detailed `prompt`, exact `model`, `duration` (seconds), and `ratio` (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`).
   - Pass uploaded images/videos via `first_frame`, `last_frame`, `reference_images`, or `reference_videos`.
   - For images, call `generate_image` with `prompt`, `model`, optional `size`, `quality`, `n`, and `reference_images`.

3. **Handle long video renders without timing out**
   - `generate_video` returns immediately with a `task_id` and renders the interactive player card, which automatically refreshes every 5 seconds.
   - If the user asks you to wait for completion, call `wait_video_status` (`max_wait_seconds: 20`). Never block indefinitely in a single request; if still processing, inform the user the card is updating live or call `wait_video_status` again.

4. **Reuse outputs (`Use as reference`)**
   - When the user clicks **Use as reference** or refers to a prior video/image, pass that URL into `reference_videos`, `reference_images`, or `first_frame` on the next `generate_video` / `generate_image` call.
