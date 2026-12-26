# History 3D Reconstruction

> Period architecture, cities and daily life reconstructed in 3D with documentary narration.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Builds evidence-labelled 3D reconstructions of historical sites for documentaries: procedural temples, columns, walls and terrain in Three.js, aerial-to-eye-level camera moves, measured callouts, and an "evidence mode" that visibly separates what survives from what is conjecture. Includes a period-accuracy checklist and a method for citing archaeological sources. Use when the user asks for an "ancient city reconstruction", "3D reconstruction of a temple", "what X looked like", "History in 3D style", "Ancient Athens 3D style", "Rome rebuilt", "castle/fortress reconstruction", "archaeology video" or "walk through an ancient building".

## Demo film

[![The Parthenon: what we know, and what we guess](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**The Parthenon: what we know, and what we guess**: The Parthenon rises from today's ruin to a reconstruction, then evidence mode marks what is attested, inferred and conjectured before the 1687 blast returns it to a ruin.
43 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py history-3d-reconstruction-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/history-3d-reconstruction-style.git ~/.claude/skills/history-3d-reconstruction-style
```

Project-only install: clone into `<your-project>/.claude/skills/history-3d-reconstruction-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `history-3d-reconstruction-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the history-3d-reconstruction-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  hillfort-gate.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  period-checklist.md
  sources-and-labelling.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Ancient Athens 3D, History in 3D. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
