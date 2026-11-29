# Clay

A Terracotta UI motion-graphics explainer.

## What it looks like

- Warm paper with a 60 px grid and drifting colour fields, a terracotta accent
- Serif-italic key words and word-by-word captions with a sliding box
- Black slash-command chips
- A dark starfield act and a terracotta flood

## Good for

Clean, calm explainers about Claude, prompts, slash commands and AI workflows.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 35-55 s, 30 fps |
| Built with | HTML motion graphics, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One ElevenLabs narrator with word timings, sound effects and music, mixed to -14 LUFS |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/clay`), then ask:

> make a clay reel about 5 slash commands that save me an hour a day

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
