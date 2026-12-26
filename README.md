# Muse Video Prompt Skill

[English](README.md) | [简体中文](README.zh-CN.md)

**A battle-tested workflow skill for Muse's built-in video generation (Muse Video): from prompt to final cut.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![GitHub stars](https://img.shields.io/github/stars/masonmosen/muse-video-prompt-skill.svg)](https://github.com/masonmosen/muse-video-prompt-skill/stargazers)

**Muse Video 2: up to 30s in a single generation — if you state the duration. This skill teaches the prompt structure that makes the full 30 seconds land.**

## What's new in v2.0.0

- Muse Video 2 raised the single-generation cap from 10s to 30s. The catch: state the target duration in the prompt, or the model defaults to 10s and compresses your beats.
- Prompt template updated: beats timed across the full stated duration.
- Stitching workflow now applies only to pieces longer than 30s.
- Added ffprobe duration verification — a 20s prompt is not proof of a 20s output.
- Availability notes updated: a 403 means region/account availability; `model_overloaded` is transient upstream load. They need different responses.
- Honesty line unchanged: built-in video does not promise face lock.

## Demo

Case notes from the library (see `references/cases/`):

- **20s single generation (2026-12-25, measured)** — with the duration stated in the prompt, one generation held a full 20.000s timeline; without a stated duration, the model defaults to 10s.
- **Hangzhou National Day trip, 30.04s, 9:16** — full-chain case: prompt → multi-segment stitching → frame verification.
- **Mahjong, 30s** — negative case, kept as a limit: snapshot does not lock faces; the three segments used different people.

## Gallery

Generated example frames showing the range of looks this skill targets — cinematic, product, anime, and phone-shot realism:

| Cinematic — rainy Tokyo | Product ad — mechanical watch |
|---|---|
| ![Cinematic rainy Tokyo](assets/gallery/cinematic-rainy-tokyo.jpg) | ![Product watch ad](assets/gallery/product-watch-ad.jpg) |
| **Anime — seaside slope** | **Phone-shot realism — Shanghai breakfast stall** |
| ![Anime seaside slope](assets/gallery/anime-seaside-slope.jpg) | ![Phone-shot breakfast stall](assets/gallery/phone-shot-breakfast-stall.jpg) |

## Install

```bash
git clone https://github.com/masonmosen/muse-video-prompt-skill.git
# Drop into your agent's skills directory, e.g.:
#   Claude Code → ~/.claude/skills/muse-video-prompt-skill/
```

## Security note

This skill ships one small helper script, `bin/extract_frames.py` (30 lines). It only calls your local `ffprobe` (to read the video duration) and `ffmpeg` (to extract frames as PNGs). It makes no network requests, downloads nothing, reads no credentials, and writes nothing except the PNG frames you ask for. If your agent asks for confirmation before installing or running it, that is its normal safety check for third-party code — you can safely approve. Prefer not to run scripts? The skill works fine without it: the six-part prompt template and the manual frame checks in `references/` need no scripts at all.

---

The hardest part of AI short video isn't hitting "generate" — it's **writing prompts that land, stitching long videos coherently, and keeping characters consistent**.
This skill is a production-hardened workflow for Muse's built-in video generation:

- **Six-part prompt template**: duration & aspect / character / setting / timed beats / camera language / audio / dialogue / restrictions — plus POV lifestyle, talking-head, and multi-segment variants
- **30s single generations**: state the duration and time your beats across the full length; split only pieces longer than 30s, chain with snapshot IDs for continuity, stitch losslessly with ffmpeg
- **Frame-extraction verification**: auto-extract frames after every generation; what matched the prompt and what drifted, in writing
- **Honesty-first**: face-lock is weak on built-in video, reference likeness isn't guaranteed — limits stated upfront, never oversold
- **Growing case library**: every experiment becomes a case card (prompt points / result / drift / lesson)

### How it differs from `muse-video-skill`

[LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) (MIT) is an excellent **pre-production engine** (script / storyboard / art direction → compiled downstream model calls); its engineering ideas (thin center + on-demand loading + deterministic scripts) are this skill's architectural blueprint.
This skill is positioned differently: **a hands-on closed loop for built-in video** — write the prompt, generate, stitch, verify, all in one place, no downstream tools required.

### Layout

```
muse-video-prompt-skill/
├── SKILL.md                  # Entry: workflow + operating rules (Agent Skills format)
├── CONSTITUTION.md           # Design constitution: honesty / final cut / short loop / compound / lean
├── README.md
├── README.zh-CN.md
├── LICENSE                   # MIT
├── references/               # On-demand domain knowledge
│   ├── prompt-template.md    # Six-part prompt template + three variants
│   ├── model-notes.md        # Built-in Muse Video capability limits (measured)
│   ├── consistency.md        # Character-consistency tactics
│   ├── dialogue.md           # Dialogue conventions (Taiwan-accented Mandarin default)
│   ├── stitch-workflow.md    # Segment → stitch → verify
│   └── cases/                # Case library (INDEX + dated case cards)
└── bin/
    └── extract_frames.py     # Frame-extraction self-check script
```

### Fits / doesn't fit

- ✅ Video prompt experiments, short video generation, multi-segment long videos, prompt craft
- ❌ Projects needing strong face-lock → use Seedance / third-party video models (this skill will tell you so)

## Sister skill: Muse Realism Studio

**Want it to look like a real person filmed on a phone?** See the sister skill [**Muse Realism Studio**](https://github.com/masonmosen/muse-realism-studio) — the calibrated phone-shot standard, an AI-look diagnosis table, and three photorealism routes. Use this skill to structure the piece; use Realism Studio when realism is the whole point.

## License

MIT © 2026 Mason Mosen

---

## More from MOSEN

- [ip-picture-workshop](https://github.com/masonmosen/ip-picture-workshop) — Photo + text → multi-page illustrated IP carousel.
- [mason-opc-motion-video](https://github.com/masonmosen/mason-opc-motion-video) — Talking-head video + script → editable motion-graphics video.
- [mosen-ad-studio](https://github.com/masonmosen/mosen-ad-studio) — Brand ads & product promos made entirely as code.
- [remake-depth-breakdown](https://github.com/masonmosen/remake-depth-breakdown) — Reference video → depth video + Seedance-ready prompts.
- [cueshot-starter-skills](https://github.com/masonmosen/cueshot-starter-skills) — Free starter skills for AI video shot planning & review.
- [reference-video-blueprint](https://github.com/masonmosen/reference-video-blueprint) — Authorized reference video → original Prompt Contract.
