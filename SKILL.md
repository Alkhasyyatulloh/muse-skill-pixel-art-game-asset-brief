---
name: muse-skill-pixel-art-game-asset-brief
description: A pixel art game asset brief skill for Muse AI that specifies sprites, tiles, and animation frames for a playable game.
---

# Pixel Art Game Asset Brief Skill for Muse AI

## Purpose

A pixel art game asset brief skill for Muse AI that specifies sprites, tiles, and animation frames for a playable game.

Use it when: You want a pixel art look but assets arrive in mismatched sizes, palettes, and styles.

It produces: An asset brief: canvas sizes, palette, sprite and tile lists, animation frame counts, and export rules.

## Inputs to gather

- Game genre and view
- Screen resolution and tile size
- Character, enemy, and item list
- Mood references you own or can license

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Lock the grid first

Tile size, sprite canvas, and scaling rule (integer scaling) before any drawing.

### 2. One palette, named roles

16-32 colors with roles: outline, skin, shadow, accent; no new colors mid-project.

### 3. Animation frame budget

Idle 2-4, walk 4-6, attack 3-5 frames; more only where gameplay reads it.

### 4. Tiles that tile

Edge-matching rules, autotile variants, and decoration layer separation.

### 5. Export and naming

Transparent PNG, lowercase names with state and frame, atlas packing note.

## Output format

An asset brief: canvas sizes, palette, sprite and tile lists, animation frame counts, and export rules.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: An asset brief: canvas sizes, palette, sprite and tile lists, animation frame counts, and export rules.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Original pixel art only; never trace or recolor another game's sprites.
- Check readability at actual game size, not zoomed in.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
