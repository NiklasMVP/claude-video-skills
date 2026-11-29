# Lantern

A calm, funny "let's do the rough maths" explainer in moonlit silhouettes.

## What it looks like

- Ink-black people and props with a thin gold rim light on deep teal, a moon or street lamp with stepped glow rings
- Letterboxed shots with the subtitle in the black bar (2-4 words at a time, numbers in amber)
- "Let's do the maths" as a gold light-line wipe into a blueprint with FIG. labels, a pencil and a ruler
- Every number on an amber badge that counts up, a glowing lantern, a forest-at-night cast
- The last shot is the first one, so the reel loops

## Good for

Back-of-the-envelope maths, "how much does X really cost", Fermi questions, calm storytelling.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 40-60 s |
| Built with | 2D canvas, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One British explainer voice from ElevenLabs and a synthesized low-passed chord pad |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/lantern`), then ask:

> make a lantern reel: how many pizzas does New York eat in a day?

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
