# Claude Video Skills

18 Claude skills that each turn a script into a finished, narrated short video in one distinct animated style: 3D dioramas, voxel worlds, pixel courtrooms, halftone comics, neon glass, kinetic type and more.

Every skill is one self-contained `SKILL.md`. It covers the whole pipeline: script, voiceover, the scene built in three.js or HTML, rendered frame by frame in headless Chrome, sound effects, the mix and the final mp4. It also includes QA rules so the result is ready to post.

## The skills

| Skill | Example | Look | Format |
|---|---|---|---|
| [paper](skills/paper) | <img src="skills/paper/examples/example.jpg" width="120"> | Papercraft 3D diorama shot like a little TV show: paper block characters, a studio, a giant paper shark | 9:16, 25-40 s |
| [voxel](skills/voxel) |  | Blocky night desk by a big city window, an orange block mascot and a creator acting out every sentence | 9:16, 40-55 s |
| [sandbox](skills/sandbox) |  | A voxel mascot hops along a path of sand discs under a cream sky while UI cards build themselves | 9:16, 35-55 s |
| [toybox](skills/toybox) |  | Blender-style toy cartoon in one sunny suburb with lawns, houses and picket fences | 9:16, 40-60 s |
| [pixel](skills/pixel) |  | Pixel courtroom on graph paper: a judge with a gavel and a jury of twelve pixel characters | 9:16, 45-60 s |
| [chibi](skills/chibi) |  | A cute glowing chibi narrator on a warm dark stage who walks, hops and lip-syncs | 9:16, 25-45 s |
| [mannequin](skills/mannequin) |  | POV horror story in a wet, hazy night subway, starring a glossy white artist's mannequin | 9:16, 30-100 s |
| [cutscene](skills/cutscene) |  | A director's cut where every beat gets its own little 3D world | 16:9, 30-45 s |
| [lyric](skills/lyric) |  | Kinetic lyric video: every sung word lands on its beat while the camera cuts through indigo duotone worlds | 9:16, 30-60 s |
| [prism](skills/prism) |  | Glass-neon explainer on a synthwave night: nebula sky, teal grid floor, one neon glass object per beat | 9:16, 35-60 s |
| [glow](skills/glow) |  | Pure black with one electric blue: line-art scenes and crowds of glowing people | 9:16, 35-60 s |
| [lantern](skills/lantern) |  | "Let's do the rough maths" explainer in moonlit flat silhouettes with a gold rim light | 9:16, 40-60 s |
| [halftone](skills/halftone) |  | Hard cuts between black and cream, one red, flat illustrations with halftone dots | 9:16, 25-45 s |
| [cutout](skills/cutout) |  | Calm "what if...?" explainer on grey graph paper with halftone die-cut stickers | 9:16, 40-55 s |
| [stamp](skills/stamp) |  | Fast motion-graphics escalation story; every spoken "but" gets a red rubber BUT stamp | 9:16, 45-60 s |
| [ink](skills/ink) |  | Kinetic type: black, charcoal and cream slides, one giant word or line drawing per beat | 9:16, 35-60 s |
| [clay](skills/clay) |  | Terracotta UI look: warm paper grid, serif-italic key words, slash-command chips | 9:16, 35-55 s |
| [dev-claude-reel](skills/dev-claude-reel) |  | Cinematic 3D conversation between a developer and a Claude character | 9:16 |

Example frames for each skill go in its `examples/` folder. More examples are coming.

Each skill ends with a worked example video. Its script uses a placeholder topic: "Sam" and his fictional app "Nova" give away a content skill for free. Swap in your own topic and names.

## Install

Copy the skill folders you want into your Claude skills folder:

```bash
git clone https://github.com/NiklasMVP/claude-video-skills
cp -r claude-video-skills/skills/* ~/.claude/skills/
```

Then ask Claude for a video in that style, for example: "make a paper reel about why my app saves people 2 hours a day".

## What you need

- Node.js and Google Chrome or Chromium (headless rendering)
- ffmpeg on your PATH
- An ElevenLabs API key in a `.env` file for the voiceover and sound effects: `ELEVENLABS_API_KEY=...` (never commit it). `lyric` runs on your own song and needs no key.

Each skill lists its own extra details, such as fonts and audio, in its `SKILL.md`.

## License

MIT, see [LICENSE](LICENSE).
