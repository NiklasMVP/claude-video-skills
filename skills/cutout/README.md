# Cutout

A calm "what if...?" explainer on grey graph paper with halftone stickers.

## What it looks like

- Light and charcoal graph paper on a camera that pans and pushes
- Monochrome halftone cut-out stickers with a white die-cut rim and a thick grey edge
- A phone chat that zooms out, a red stamp, app tiles wired to a file, a dark price card, a light bulb with a dimmer dial
- Corner-bracket boxes that type, a line-art lock on navy, a bokeh space with big italic serif words
- One centred caption block typed word by word at the top, ending on white with highlighter pills

## Good for

"What if the biggest problem with X isn't..." reels, thoughtful product takes, calm explainers.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 40-55 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One ElevenLabs narrator and a synthesized groove that comes in after a dry hook |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/cutout`), then ask:

> make a cutout reel: what if the problem with note apps isn't the app?

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
