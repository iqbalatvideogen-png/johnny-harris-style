# Johnny Harris-Style Geopolitical Maps

> 3D globe and relief maps, chokepoint zooms, route arcs and journalist-on-the-map storytelling.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Produces map-driven geopolitical explainers in a Johnny Harris-style look: a paper globe that spins to a red pin, a dive into embossed relief maps, gold and cyan shipping lanes, measuring calipers, torn-paper label slips, brush-stroke highlights and crumpled-paper texture. Covers palette, type, texture, map data sources and licences (Natural Earth, OpenStreetMap, NASA, terrain tiles), projections, drawing GeoJSON coastlines in Canvas, camera grammar, shot recipes, sound and narration, plus a runnable Canvas2D template in 16:9 and 9:16. Use when the user says "Johnny Harris-style", "like Johnny Harris", "geopolitics map video", "chokepoint explainer", "why this border/strait matters", "map flyover documentary" or wants a curious, first-person map story about places and power.

## Demo film

[![The Strait of Hormuz](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**The Strait of Hormuz**: A paper globe drops a pin on the Gulf, tankers converge on one exit, and calipers measure the 34 km gap that a fifth of the world's oil squeezes through.
42 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py johnny-harris-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/johnny-harris-style.git ~/.claude/skills/johnny-harris-style
```

Project-only install: clone into `<your-project>/.claude/skills/johnny-harris-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `johnny-harris-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the johnny-harris-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  narrow-strait-request.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  map-data.md
  shot-recipes.md
  style-bible.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of Johnny Harris, Wendover Productions, RealLifeLore. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
