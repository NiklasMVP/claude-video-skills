# Pixel

A courtroom of pixel Claudes on graph paper.

## What it looks like

- A judge in a white barrister wig with a gavel over a hard-shadow plaque
- The case: a file chip or a typed pitch card on an isometric orange slab
- Twelve pixel-Claude jurors on two benches with role icons, speech and quote bubbles
- Vote paddles that flip to a cross or a check while a meter counts them, GUILTY / NOT GUILTY stamps
- Stat chips, a comment box that types the keyword, headlines that change on every phrase, a camera that pans between stations

## Good for

"What happens if 12 Claudes judge X" reels, reviews, verdicts on ideas, pitches or products.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 45-60 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One calm ElevenLabs narrator and a synthesized music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/pixel`), then ask:

> make a pixel reel where 12 Claudes judge my startup idea

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
