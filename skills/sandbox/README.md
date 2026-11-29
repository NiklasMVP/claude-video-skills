# Sandbox

Claude narrates as a voxel mascot hopping along a path of sand discs.

## What it looks like

- A blocky orange voxel mascot hopping from one round sand disc to the next under a cream sky, one story step per disc
- White UI cards that build themselves out of flying cubes, voxel props that burst apart
- Dark "CLAUDE · MADE THIS" pills and a step chip with dots
- Word-by-word captions with the newest word in chartreuse, a title card a firecracker sets on fire
- A crane shot over the whole path as it lights up, then COMMENT and the keyword built from voxels

## Good for

Step-by-step reels: "Claude built this in 5 steps", walkthroughs of a process, anything with a clear sequence.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 35-55 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One ElevenLabs narrator (Claude speaks in first person) and a music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/sandbox`), then ask:

> make a sandbox reel where Claude explains how it built a landing page in 5 steps

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
