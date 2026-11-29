# Voxel

A blocky 3D night desk by a big city window.

## What it looks like

- A voxel desk at night in front of a big window with a lit city
- An orange Claude block and a creator in a blue cap who act out every sentence
- A torn paper banner on tape and a counter badge for numbers
- Orange torn-paper word captions and a terminal bar at the bottom

## Good for

Tool and workflow explainers where two characters play out what happens: "I asked Claude to...", "here is how this repo works".

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 40-55 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One ElevenLabs narrator and a music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/voxel`), then ask:

> make a voxel reel about turning a spreadsheet into a dashboard

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
