# Lyric

A kinetic lyric video where every sung word lands on its beat.

## What it looks like

- A new three.js world every 1.5-3 s in indigo duotone: pale periwinkle paper worlds and deep night-indigo worlds
- Extruded 3D words in a fisheye grid room, lyric lines wrapped round a spinning ring tower
- Slab cards and ransom letters in a dark grid tunnel, a pen writing the line on graph paper
- A title whose letters slam in on a disc, word pills flying at the lens, 3D shapes raining on a floor
- Whip pans, flashes, zoom blur, bloom, grain and a tiny zoom on every beat

## Good for

Music reels, turning a script into a song plus video, anything where words should hit on the beat. Needs no ElevenLabs key.

## Specs

| | |
|---|---|
| Format | 9:16 (1080x1920), 30-60 s |
| Built with | three.js, rendered frame by frame in headless Chrome, encoded with ffmpeg |
| Voice and sound | No voiceover: your own song (for example made in Suno); Whisper times every word, a beat tracker finds the grid |
| You need | Node 22+, Chrome or Edge with WebGL, ffmpeg, Python 3 with numpy and faster-whisper, and your own song (MP3, 30-60 s). No ElevenLabs key |

## Use it

Copy this folder into your Claude skills folder (`~/.claude/skills/lyric`), then ask:

> make a lyric video for my song about shipping on a Friday

The full build (script rules, the exact look, voice, directing, render, sound, checks) is in [SKILL.md](SKILL.md). Its worked example uses a placeholder topic, so swap in your own.
