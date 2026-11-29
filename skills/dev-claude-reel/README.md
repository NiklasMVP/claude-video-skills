# Dev <-> Claude reel

A cinematic 3D conversation between a developer and a Claude character.

## What it looks like

- A short dialogue scene: the developer asks, Claude answers, the camera cuts between them
- Characters, set and look are yours to design; the skill gives the pipeline and the shot rules
- QA rules that catch buggy or weird movement before you post

## Good for

Dialogue reels, "I asked Claude to..." skits, a base for building your own 3D characters and sets.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920) |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | Two ElevenLabs voices (developer and Claude) |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/dev-claude-reel`), then ask:

> make a dev-claude reel where a developer asks Claude to fix a bug at 3 AM

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
