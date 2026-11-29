# Halftone

Hard cuts between black and cream, one red, halftone-dot illustrations.

## What it looks like

- Near-black and warm cream with one red as the only colour (glowing on black)
- Flat illustrations whose dark parts are halftone dots: a hand with a glowing phone, a fast-scrolling phone, red equaliser bars, a swinging price tag, a stamped receipt, puppet strings that snap
- A mono HUD with signal bars and a night clock
- Left-aligned captions where a small grey line sets up one huge slammed word

## Good for

Moody 3 AM / doomscroll reels, "the truth about X", hard-hitting short scripts with one big word per beat.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 25-45 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One hushed ElevenLabs voice with long pauses over a drone and heartbeat bed that falls silent on the turn |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/halftone`), then ask:

> make a halftone reel about why you can't stop scrolling at night

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
