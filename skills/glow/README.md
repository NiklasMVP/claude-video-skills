# Glow

Pure black with one electric blue that glows.

## What it looks like

- A line-art shop and a crowd of thousands of glowing people the camera pulls back into
- A blue loyalty-style card whose slots stamp in, a paper card that flips and falls to dust, dark wallet cards
- A calm app window with chat cards, a night skyline whose windows light up blue, a glowing chip on a counter
- iPhone list, compose and lock screens with a notification dropping in
- Captions at the top typed letter by letter, and an end card with a huge glowing keyword over the crowd

## Good for

Calm, premium explainers: payments, wallets, loyalty, apps, "how this business really works".

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 35-60 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One calm ElevenLabs narrator, a synthesized music bed and sounds |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/glow`), then ask:

> make a glow reel about how loyalty apps make money

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
