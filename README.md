# Nibby

Nibby is a custom Codex pet: a funny blue alien with visible blinking eyes, a dramatic crying animation, and corrected left/right walking rows.

![Nibby contact sheet](preview/contact-sheet.png)

## Files

- `pet.json` - Codex pet manifest.
- `spritesheet.webp` - Codex-compatible `1536x1872` pet atlas.
- `preview/contact-sheet.png` - full animation contact sheet.
- `preview/videos/` - per-state preview clips.
- `qa/validation.json` - atlas validation output.

## Install

Place this folder at:

```text
~/.codex/pets/nibby
```

The package expects `pet.json` and `spritesheet.webp` to stay together in the same folder.

## Validation

The packaged atlas validates as:

- Format: `WEBP`
- Mode: `RGBA`
- Size: `1536x1872`
- Errors: none
- Warnings: none

## Animation Rows

Nibby includes the required Codex pet rows:

- `idle`
- `running-right`
- `running-left`
- `waving`
- `jumping`
- `failed`
- `waiting`
- `running`
- `review`

The `running-left` and `running-right` rows were intentionally swapped in the final package to match Codex scroll direction behavior.
