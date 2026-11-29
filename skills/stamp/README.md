# Stamp

A fast escalation story where every "but" gets a red BUT stamp.

## What it looks like

- Glossy magenta app windows on a near-black grid with a magenta stage beam, hard flips to an off-white grid
- One window per beat that keeps evolving: counters roll, cards whip in, a cursor clicks and drags, wires carry pulses
- Big numbers that snap into a selection box with a burst and confetti
- A red rubber BUT stamp slammed on screen every time the voice says "but"
- Word-by-word captions at the top with magenta selection boxes and emoji

## Good for

"You want X. So you do A, but..." escalation explainers, problem-solution reels that build to a product.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 45-60 s |
| Built with | HTML / canvas motion graphics, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | A quick male ElevenLabs voice, a bass-heavy 105 bpm bed and ~300 sound cues |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/stamp`), then ask:

> make a stamp reel: you want more clients, so you post daily, but...

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
