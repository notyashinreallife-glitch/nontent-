<!-- Uncomment once assets/nontent-banner-1280x640.png is uploaded:
<p align="center">
  <img src="assets/nontent-banner-1280x640.png" alt="Nontent Lab — AI Cinema Lab" width="100%" />
</p>
-->

<p align="center">
  <strong>NONTENT</strong> · <code>/ˈnɒn-tɛnt/</code> · <em>noun</em><br/>
  Cinema is subtraction. Turning nontent into content in public.
</p>

<p align="center">
  <a href="https://www.instagram.com/nontent.ai/"><img src="https://img.shields.io/badge/SCREENING_ROOM-INSTAGRAM-080808?style=flat-square&labelColor=080808&color=6E6E6A" alt="Instagram"/></a>
  <img src="https://img.shields.io/badge/FPS-24-080808?style=flat-square&labelColor=080808&color=E62B1E" alt="24fps"/>
  <img src="https://img.shields.io/badge/LICENSE-MIT-080808?style=flat-square&labelColor=080808&color=ECECE6" alt="License"/>
</p>

---

## Thesis

Most AI video looks generated for one reason: **nobody directed it.** Buzzwords replaced blocking, unmotivated fill replaced shadow, and infinite volume replaced taste.

**Nontent** (`non-` + `content`, stressed *NON-tent*) is an open-source cinema lab and visual filter run by a working cinematographer. Every repository folder maps directly to a published Study ID—documenting the optical grammar, lighting motivation, shot sheets, and redactions behind the final cut.

> **The First Rule:** If the audience notices the AI, the shot failed.

---

## Ecosystem

| Surface | Role | Link |
| :--- | :--- | :--- |
| **Instagram & Shorts** | The Screening Room — studies, redactions, and 24fps cuts | [instagram.com/nontent.ai](https://www.instagram.com/nontent.ai/) |
| **GitHub** | The Lab — optical schemas, prompt architectures, and pipelines | This repository |
| **Reddit** | The Essay Room — long-form cinema theory and critiques | Coming soon |
| **Discord** | The Cutting Room — `#00-manifesto`, `#01-dailies`, `#02-nontent-redactions` | Coming soon |
| **X** | The Discourse Engine — raw vs. directed comparisons | Coming soon |

---

## Study Index

| Study ID | Title | Format | Focus | Path |
| :--- | :--- | :--- | :--- | :--- |
| `STUDY-001` | The Manifesto Reel | 9:16 Reel · 2.39:1 | Subtraction thesis & audio rhythm | `./studies/001-manifesto/` |
| `STUDY-002` | Nontent vs. Content | 4:5 Carousel (6) | Word anatomy & prompt redaction | `./studies/002-nontent-vs-content/` |
| `STUDY-003` | Nontent Creator | 4:5 Carousel (10) | Movement lexicon & bio credential | `./studies/003-nontent-creator/` |
| `STUDY-004` | Optical Grammar | 4:5 Carousel (5) | 24mm / 50mm / 85mm psychology | `./studies/004-optical-grammar/` |
| `STUDY-005` | Open-Source Lab Launch | 9:16 Reel | Pipeline & community walkthrough | `./studies/005-lab-launch/` |
| `STUDY-006` | Raw Gen vs. Directed Cut | 9:16 Reel | Slop correction in three steps | `./studies/006-raw-vs-directed/` |
| `STUDY-007` | The Silent Cut | 9:16 Reel · 2.39:1 | Room tone, grain, and hold duration | `./studies/007-silent-cut/` |

---

## Repository Layout

```text
nontent-lab/
├── assets/
│   ├── nontent-banner-1280x640.png
│   ├── wordmark-void-black.svg
│   ├── wordmark-celluloid-stock.svg
│   └── monogram-viewfinder.svg
├── schemas/
│   ├── camera-sheet.yaml
│   └── redaction-rules.md
├── studies/
│   ├── 001-manifesto/
│   ├── 002-nontent-vs-content/
│   ├── 003-nontent-creator/
│   ├── 004-optical-grammar/
│   ├── 005-lab-launch/
│   ├── 006-raw-vs-directed/
│   └── 007-silent-cut/
├── pipelines/
│   ├── grain-and-halation.md
│   └── color-tokens.json
└── CONTRIBUTING.md
```

---

## Camera Sheet Schema (Prompt Redaction Example)

Stop pasting hype adjectives into a prompt box. Treat the model like an unruly camera department that requires explicit optics and lighting plots.

**Redacted (`NONTENT`):**
```text
cinematic 8k hyperrealistic unreal engine lighting moody masterpiece
```

**Directed (`CONTENT`):**
```yaml
study_id: STUDY-006
camera:
  aspect_ratio: "2.39:1"
  focal_length_mm: 50
  aperture: "T1.4"
  fps: 24
  movement: "locked_off"        # Cut before synthetic drift begins
lighting:
  key_source: "single tungsten desk practical, camera left"
  fill: "negative_fill_right"   # Preserve shadow falloff
  color_temp_k: 3200
texture:
  stock_reference: "35mm tungsten negative"
  grain: "organic, fine-medium"
  skin: "matte, unretouched, natural pore micro-contrast"
forbidden_tokens:
  - "8k"
  - "hyperrealistic"
  - "unreal engine"
  - "volumetric glow"
  - "neon rim"
edit_notes:
  hold_seconds: 4.2
  cut_reason: "exit before shoulder warp at frame 108"
```

---

## Visual Tokens

| Token | Hex | Role |
| :--- | :--- | :--- |
| `Void Black` | `#080808` | Primary canvas (darkroom negative) |
| `Celluloid Stock` | `#ECECE6` | Primary ink / light-mode archival stock |
| `Silver Halide` | `#6E6E6A` | 1px contact-sheet borders & camera HUD metadata |
| `Splice Vermilion` | `#E62B1E` | Strictly under 5% of frame — redaction bars & tally dot only |

**Type Hierarchy:** `Inter Tight` / `PP Neue Montreal` (headlines) · `Inter` (body) · `Instrument Serif Italic` (1–2 interrupt words max) · `JetBrains Mono` (HUD metadata & indices).

---

## Contributing (The Nontent Filter)

Before opening a pull request or sharing a workflow in `#01-dailies` (opening soon):

1. **No tool-hype lists.** Submit reproducible optical tests, lighting plots, or editing notes—not model promo announcements.
2. **State the cut.** Every study PR documents what you *deleted* and why.
3. **Verify optical honesty.** Confirm motivated key light direction, consistent focal length across cuts, and natural cadence at 24fps.
4. **Keep metadata clean.** Tag submissions using `STUDY-XXX` and include `camera-sheet.yaml`.

---

## License

Workflows, schemas, and scripts are released under the **MIT License** (adjust as needed). Visual study frames and the **Nontent** Spliced `N` wordmark / `[N•]` monogram remain copyright of Nontent Lab unless marked otherwise.
