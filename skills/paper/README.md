# Paper

A papercraft 3D diorama, shot like a little TV show.

## What it looks like

- Orange construction-paper block characters sitting in leather armchairs
- A studio whose grid windows light up, a giant paper shark, a corridor with a glowing doorway
- Flat paper dioramas: green felt with a conveyor, a brick wall with sticky notes, a grey office with a paper city
- A torn paper banner taped across the top for every beat, orange torn-paper word tags as captions
- A blue news chyron with a foamy water edge, round speech bubbles with drawn faces, a big COMMENT bubble at the end

## Good for

Story reels about a product or a deal (Shark-Tank style), "this AI does X" explainers, anything that should feel handmade and playful.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 25-40 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One fast ElevenLabs narrator and a music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/paper`), then ask:

> make a paper reel about how my app saves people 2 hours a day

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
