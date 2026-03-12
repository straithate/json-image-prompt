# json-image-prompt

A Claude Code skill for generating structured JSON prompts for AI image generation via Nano Banana 2.

## Features

- **Adaptive questioning** — starts minimal (subject, style), deepens on demand (lighting, camera, composition, effects)
- **33 curated presets** — general, web design, game design, app design, cross-over
- **User presets** — save and recall your favorite configurations
- **Context inference** — auto-picks aspect ratio, resolution, and thinking level from your prompt
- **Version history** — branch from any prior generation, compare versions
- **Optimized for Nano Banana 2** — narrative prompts with hex colors, ALL CAPS negatives, camera specs

## Install

```bash
npx skills add straithate/json-image-prompt --global
```

Or for project-level:

```bash
npx skills add straithate/json-image-prompt
```

## Usage

Invoke the skill by asking Claude to generate an image. The skill walks you through:

1. Describe what you want (freeform)
2. Optionally go deeper (lighting, camera, composition)
3. Review inferred settings (resolution, aspect ratio)
4. Generate via Nano Banana 2
5. Refine iteratively or save as a preset

### Quick Start

> "Generate an image of a cyberpunk cat in a neon alley"

### Using Presets

> "Use the cinematic preset for a mountain landscape"

> "Show presets"

### Saving Your Own

> "Save as preset my-dark-portraits"

## Presets

| Category | Count | Examples |
|----------|-------|---------|
| General | 7 | cinematic, photorealistic, anime, fantasy-art |
| Web Design | 7 | web-hero-section, web-product-mockup, web-icon-asset |
| Game Design | 8 | game-character-concept, game-card-art, game-pixel-sprite |
| App Design | 9 | app-icon, app-store-screenshot, app-onboarding-illustration |
| Cross-over | 2 | logo-concept, mood-board |

## Requirements

- Claude Code with Nano Banana 2 MCP server configured
- `npx skills` CLI for installation

## How It Works

The skill uses a master JSON schema (`references/schema.json`) to structure prompts across 3 tiers of detail. Each field maps to a distinct prompt segment to prevent concept bleeding. Context inference rules in `assets/prompt_config.yaml` auto-select API parameters based on your prompt content.

Prompts are assembled using techniques proven by research to improve Nano Banana 2 output:
- Hex color codes for precise colors
- ALL CAPS negative directives for better adherence
- Camera model names for photorealism
- Narrative structure with embedded technical specs

## License

Apache 2.0
