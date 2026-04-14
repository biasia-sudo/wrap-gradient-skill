# wrap-gradient-skill

A portable AI skill for generating perceptual CSS gradients with a preset-first workflow based on the [`wrap-gradient`](https://github.com/BIAsia/wrap-gradient/tree/main/config) palette library.

It is designed to work as a generic skill for agents such as Codex, Claude Code, and OpenClaw.

## What it does

- prefers curated presets before inventing new gradients
- maps requests to color families such as `RedYellow`, `BluePurple`, `Dark`, and `Light`
- defaults to perceptual CSS interpolation
- uses `oklab` for 3+ stop gradients
- uses `oklch` for 2-stop gradients

## Install

### Install from GitHub repo

```bash
npx skills add biasia-sudo/wrap-gradient-skill -y -g
```

### Install from raw SKILL.md

```bash
npx skills add https://raw.githubusercontent.com/biasia-sudo/wrap-gradient-skill/main/SKILL.md -y -g
```

## Usage

Ask your agent things like:

- `make me a soft pastel hero gradient`
- `give me a dark cinematic gradient for a landing page`
- `convert this to an oklab gradient`
- `pick a blue-purple gradient preset for a poster`
- `make a 2-color gradient in oklch using mint and coral`

## Skill behavior

The skill uses this workflow:

1. choose the closest preset family first
2. pick a close preset from the bundled references
3. adapt the preset only if needed
4. output compact CSS using `linear-gradient(...)`

## Repository layout

```text
.
├── SKILL.md
├── README.md
└── references/
    ├── presets.md
    └── oklch-two-stop-presets.md
```

## Compatibility notes

- `SKILL.md` is at the repo root for maximum installer compatibility
- bundled references are relative to `SKILL.md`
- the skill is not tied to OpenClaw-specific tools
- the output format is standard CSS, so any coding agent can use it

## Credit

Preset source data comes from the `wrap-gradient` config set:

- <https://github.com/BIAsia/wrap-gradient/tree/main/config>
