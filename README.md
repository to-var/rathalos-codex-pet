# Rathalos Codex Pet

A compact red-and-black fire wyvern pet for Codex, inspired by Rathalos and redesigned as a friendly desktop companion. The asset set includes the final spritesheet, extracted animation frames, preview GIFs, QA artifacts, prompts, and generation metadata.

## Final Assets

- `final/spritesheet.webp` - primary transparent RGBA spritesheet
- `final/spritesheet.png` - PNG copy of the spritesheet
- `final/validation.json` - validation report for the final spritesheet
- `qa/contact-sheet.png` - contact sheet for quick visual review
- `qa/previews/*.gif` - animated previews for each state

## Install From GitHub

OpenAI's hatch-pet package contract installs custom pets under `${CODEX_HOME:-$HOME/.codex}/pets/<pet-id>/` with two files side by side:

```text
pet.json
spritesheet.webp
```

To install this pet from a GitHub checkout, clone the repository, copy the final spritesheet into the Codex pets folder, and add the manifest.

Windows PowerShell:

```powershell
git clone <repo-url> rathalos-codex-pet
cd rathalos-codex-pet

$petDir = Join-Path $env:USERPROFILE ".codex\pets\rathalos"
New-Item -ItemType Directory -Force -Path $petDir | Out-Null
Copy-Item .\final\spritesheet.webp (Join-Path $petDir "spritesheet.webp") -Force

@'
{
  "id": "rathalos",
  "displayName": "Rathalos",
  "description": "A compact red-and-black fire wyvern pet inspired by Rathalos, redesigned as a friendly Codex companion.",
  "spritesheetPath": "spritesheet.webp"
}
'@ | ForEach-Object {
  [System.IO.File]::WriteAllText(
    (Join-Path $petDir "pet.json"),
    $_,
    [System.Text.UTF8Encoding]::new($false)
  )
}
```

macOS or Linux:

```bash
git clone <repo-url> rathalos-codex-pet
cd rathalos-codex-pet

pet_dir="${CODEX_HOME:-$HOME/.codex}/pets/rathalos"
mkdir -p "$pet_dir"
cp final/spritesheet.webp "$pet_dir/spritesheet.webp"
cat > "$pet_dir/pet.json" <<'JSON'
{
  "id": "rathalos",
  "displayName": "Rathalos",
  "description": "A compact red-and-black fire wyvern pet inspired by Rathalos, redesigned as a friendly Codex companion.",
  "spritesheetPath": "spritesheet.webp"
}
JSON
```

After installing, open Codex and refresh custom pets from `Settings > Appearance > Pets`, then select `Rathalos`. You can also wake the selected pet in a Codex session with `/pet`.

## Spritesheet Layout

The atlas is arranged as an 8 column by 9 row grid.

| Property | Value |
| --- | --- |
| Atlas size | `1536 x 1872` |
| Cell size | `192 x 208` |
| Columns | `8` |
| Rows | `9` |
| Format | Transparent RGBA WebP / PNG |

## Animation States

| Row | State | Frames | Purpose |
| ---: | --- | ---: | --- |
| 0 | `idle` | 6 | Calm resting, breathing, and blinking loop |
| 1 | `running-right` | 8 | Rightward drag movement loop |
| 2 | `running-left` | 8 | Leftward drag movement loop |
| 3 | `waving` | 4 | Greeting or attention gesture |
| 4 | `jumping` | 5 | Hover or playful jump |
| 5 | `failed` | 8 | Blocked, failed, or cancelled reaction |
| 6 | `waiting` | 6 | Waiting for approval, help, or user input |
| 7 | `running` | 6 | Active task work or processing |
| 8 | `review` | 6 | Ready or completed output review |

Unused cells at the end of shorter rows are transparent.

## Repository Contents

```text
decoded/                  Source row images decoded from generation outputs
final/                    Exported spritesheets and validation report
frames/                   Individual transparent animation frames
prompts/                  Base and per-state generation prompts
qa/                       Review data, contact sheet, and preview GIFs
references/               Canonical base image and layout guides
imagegen-jobs.json        Image generation job manifest
pet_request.json          Pet specification and atlas metadata
```

## Validation

The final build passed validation:

- `qa/review.json`: `ok: true`
- `final/validation.json`: `ok: true`
- No reported errors or warnings
- No transparent RGB residue pixels in the final WebP

## Usage Notes

Use `final/spritesheet.webp` as the main runtime asset. Each animation frame is addressed by row and column using `192 x 208` cells. For tools that prefer standalone images, use the extracted frame folders under `frames/<state>/`.

The character is a Rathalos-inspired original mascot sprite, not a direct copy of any Monster Hunter model, logo, or official artwork.
