# Design Director for Codex

An offline, instruction-only Codex skill for directing multidisciplinary design work from brief and concept selection through production specifications and visual QA.

## What it covers

- Brand identity and corporate identity programs
- Logo systems, visual language, and design tokens
- UI styling and cross-format product design direction
- Presentations, banners, campaigns, and social graphics
- Icon systems and multi-format asset families
- Creative briefs, concept comparison, and art direction
- Accessibility, brand consistency, export planning, and QA
- Routing complex requests into coherent design workstreams

## Install in Codex Windows App

1. Download or clone this repository.
2. Copy the repository folder to `C:\Users\<username>\.codex\skills\design`.
3. Reopen Codex Windows App so the skill is discovered.
4. Invoke it with `$design`.

No packages, scripts, templates, remote assets, or additional skills are required.

## Example prompts

### Direct a visual identity project

> Use $design to turn this company brief into three differentiated visual identity directions. Define the strategic idea, typography, color logic, image style, logo behavior, risks, and selection criteria.

### Plan a product launch system

> Use $design to create one coherent art direction for a product launch across a landing page, pitch deck, social banners, email header, and event signage. Define shared tokens and format-specific adaptations.

### Review a mixed asset set

> Use $design to review these UI screens, slides, and campaign graphics for hierarchy, accessibility, brand consistency, production readiness, and cross-format coherence. Prioritize the fixes.

## Operating model

The skill treats the user request and authorized local material as its evidence base. It requires confirmation before file changes and does not use network services, external APIs, dependency installation, environment variables, secrets, remote assets, executable helpers, or supplementary files.

## Repository contents

- [`SKILL.md`](SKILL.md) - complete Codex instructions
- [`agents/openai.yaml`](agents/openai.yaml) - Codex UI metadata
- [`LICENSE`](LICENSE) - MIT License

## License

MIT
