# Paper Cut-out Storybook

> Multiplane paper-cut and vintage collage animation for stories, essays and natural history.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.2.0.

Creates cut-paper storybook animation in pure Canvas2D: multiplane parallax landscapes with torn edges and paper grain, hinged cut-out puppets with brass-brad joints, limited or two-colour ink palettes, gentle camera pushes and match cuts, with a title banner that swings on strings. Works for explainers, fables, history and children's stories in 16:9 and 9:16. Use when the user asks for a "paper cutout animation", "cut paper style", "storybook animation", "TED-Ed style", "School of Life style collage", "papercraft explainer", "risograph look", "two-colour print style", "Lotte Reiniger-like silhouettes" or "picture book video".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/ted-ed-paper-cutout-style.git ~/.claude/skills/ted-ed-paper-cutout-style
```

Project-only install: clone into `<your-project>/.claude/skills/ted-ed-paper-cutout-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `ted-ed-paper-cutout-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the ted-ed-paper-cutout-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  why-we-procrastinate.md
references/
  paper-look.md
  puppet-rigging.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of TED-Ed, The School of Life. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
