# Chibi

A cute glowing chibi narrator on a warm dark stage.

## What it looks like

- A chibi narrator who walks, hops with squash and stretch, lip-syncs and changes pose and face on nearly every word
- Sunglasses he flings off and catches back on, a perspective floor grid
- A mono chapter bar ("● 03 / 11 — PRICE") with a progress line
- Tilted dark-glass UI cards and mono tags that land one per word
- Mid-screen captions in 1-3 word chunks over a giant outlined ghost word; white-outs on reveals, a "Comment KEYWORD" end card

## Good for

Mascot or character explainers, chapter-by-chapter tool breakdowns, energetic "here is everything about X" reels.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 25-45 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One energetic ElevenLabs narrator, a synthesized sound kit and a music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/chibi`), then ask:

> make a chibi reel that explains a new AI tool in 8 chapters

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
