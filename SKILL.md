---
name: gradients
description: Generate and refine CSS gradients with a preset-first workflow grounded in the wrap-gradient palette system. Use when asked to create a gradient, pick a gradient for a UI/background/poster, translate a mood or color family into a gradient, or convert gradients to perceptual CSS using oklab/oklch. Prefer the bundled presets by family before inventing new stops.
---

# Gradient Workflow

Default to perceptual interpolation.

- Use `linear-gradient(in oklab, ...)` for gradients with 3 or more stops.
- Use `linear-gradient(in oklch, ...)` for 2-stop gradients.
- Keep stop positions explicit when the source preset already defines them.
- Output plain CSS unless the user asks for another format.

## Preset-first selection

Start from a preset family before making a custom gradient.

- `RedYellow`: warm, sunrise, peach, coral, orange, sunset
- `BluePurple`: cool, dusk, dreamy, cosmic, violet, night-sky
- `GreenYellow`: spring, mint, meadow, lake, fresh, teal-green
- `Contrast`: loud, editorial, colorful, statement, high-contrast
- `Dark`: moody, luxury, cinematic, deep dark backgrounds
- `Light`: airy, pastel, soft product backgrounds, gentle hero sections

If the request clearly matches one of those families, read `references/presets.md` and pick 2-4 close candidates.
If the request is for a simple 2-color gradient, also read `references/oklch-two-stop-presets.md`.

## Adaptation rules

When adapting a preset:

- Preserve the family mood before changing individual stops.
- Prefer nudging lightness/chroma over replacing every hue.
- Keep multi-stop gradients multi-stop unless the user asks to simplify.
- If the user gives exact brand colors, use those colors but keep `oklab`/`oklch` interpolation.
- If a preset is close but not exact, say which preset you started from.

## Output pattern

Provide a compact answer in this order:

1. Best-match preset or family
2. Final CSS gradient
3. Optional 1-line note about why it fits

Example:

```css
background: linear-gradient(in oklab, #DDDFEE 0%, #DAA1AF 42.3%, #5572B6 79.8%, #7C62A5 100%);
```

## Reference files

- Read `references/presets.md` for the full wrap-gradient preset catalog grouped by family.
- Read `references/oklch-two-stop-presets.md` for 2-stop pairings that should stay in `oklch`.
