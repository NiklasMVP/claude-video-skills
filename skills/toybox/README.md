# Toybox

A Blender-style toy cartoon in one sunny suburb.

## What it looks like

- A striped lawn, white houses with orange-red roofs and blue shutters, picket fences, a lumpy tree, a patio grill, puffy clouds
- Vinyl-toy characters with big heads and painted faces: a kid in an orange hoodie, a dad in a teal polo, a grandma, a raccoon in a business suit, a tin robot
- A second-person escalation story ("If you... congratulations! You've built... So, you...") where every fix grows the build on screen
- A cut every ~1.2 s, one caption word at a time (white, key words yellow)
- Big sticker words with a thick black outline slammed next to the thing they name

## Good for

"How X becomes Y" escalation reels, explaining why something gets complicated, funny takes on building products.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 40-60 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | One fast ElevenLabs narrator and a music bed |
| You need | Node.js, Chrome or Chromium, ffmpeg, and an ElevenLabs API key in `.env` (`ELEVENLABS_API_KEY=...`) |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/toybox`), then ask:

> make a toybox reel about how a simple to-do app turns into a whole company

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
