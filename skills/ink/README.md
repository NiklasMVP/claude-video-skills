# Ink

Kinetic type: one giant word or line drawing per spoken beat.

## What it looks like

- Black, charcoal and cream slides that flip every ~2 s
- One giant word, number or line drawing per beat that resolves on its key word
- A word-by-word caption with a boxed key word
- A small "EDITED BY CLAUDE" header with a progress line

## Good for

Faceless explainers, quotes and hot takes, any script where the words themselves carry the video.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 35-60 s, 30 fps |
| Built with | HTML / CSS, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One ElevenLabs narrator with word timings |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/ink`), then ask:

> make an ink reel about the 3 rules I use to write hooks

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
