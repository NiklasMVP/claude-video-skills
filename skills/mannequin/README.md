# Mannequin

A POV horror story in a wet, hazy night subway.

## What it looks like

- A glossy white artist's mannequin with a painted cartoon face, and a black mannequin with glowing eyes that comes up behind him
- White brick tiles with a teal band, navy station signs, red seats, fluorescent tubes, a dot-matrix NEXT TRAIN board
- A silent lit train and a taped night-shift note
- Hard cuts every ~2 s, each a slow push-in, white bold captions of 1-3 words, lights dying from far to near
- An ending with two choice pills (1 GET ON / 2 STAY) that draw lines to what they mean

## Good for

Choose-your-path horror, "what would you do?" POV stories, creepy second-person scripts that drive comments.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 30-100 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | ElevenLabs, a free neural voice or your own recording, over a synthesized subway drone |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/mannequin`), then ask:

> make a mannequin reel: you miss the last train and a stranger offers you a ride

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
