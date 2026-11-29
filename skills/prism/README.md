# Prism

A glass-neon explainer on one synthwave night.

## What it looks like

- A violet-navy sky with nebula clouds and stars over a teal perspective grid floor
- One neon-rimmed glass object per beat: stacked glass slabs, app tiles with locks that flip open, a spinning glass cube, a wireframe globe, typing terminals, a count-up card, a prism splitting a beam into a neon fan
- A big headline at the top whose words blur in as they are said, key words in neon
- A dark glass caption pill of 2-3 words with the spoken word underlined
- Blur and light-streak transitions; the ask as a COMMENT pill, a typed comment and a "sent" DM

## Good for

"This AI tool lets you..." reels, tech and product explainers that should feel sleek and futuristic.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 35-60 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | A quick male ElevenLabs voice, a synthesized synth bed and soft UI sounds |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/prism`), then ask:

> make a prism reel about an AI tool that writes your emails

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
