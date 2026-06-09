# AI Glossary Carousel Kit

Everything you need to spin up a new letter of the **A→Z AI-glossary** LinkedIn carousel series at pixel parity with the master design — by hand, or by handing it to any AI.

## What's in here

| File | What it's for |
|------|---------------|
| **template.html** | The working skeleton. Full CSS baked in + one of every slide type with `{{TOKENS}}` and inline build notes. Fill it in → done. |
| **Build Spec.md** | The complete, letter-agnostic design spec — every token, coordinate, radius, type size, and the diagram recipes. The source of truth. |
| **PROMPT.md** | Copy-paste prompt + a fill-in content sheet. Drop a letter's content in and hand the whole thing to an AI. |
| **Caption Playbook.md** | How to write the LinkedIn caption + the "post acc" strategy (handles, @mentions, framing). |
| **deck-stage.js** | The runtime that scales each 1080×1350 slide to fit any screen and handles swipe/keyboard nav + PDF export. |
| **assets/** | Drop the tool logo and the person's photo here. |

## The 60-second workflow

1. **Gather the letter's content** — its terms (+ tool + person) from your glossary source. (See Build Spec §6.)
2. **Option A — by AI:** open `PROMPT.md`, fill the content sheet, paste it + `Build Spec.md` into your model. Ask for a finished `index.html`.
   **Option B — by hand:** open `template.html`, replace every `{{TOKEN}}`, duplicate the TERM `<section>` once per term, build each diagram from divs.
3. **Add art:** put the tool logo + person photo in `assets/` and point the `<img>` tags at them.
4. **Renumber:** every footer reads `NN / TOTAL`, where `TOTAL = (#terms + 6)`.
5. **Preview:** open the HTML in a browser. Swipe / arrow-key through. Export to PDF for posting, or screenshot each slide at 1080×1350.
6. **Post:** follow `Caption Playbook.md`.

## The fixed slide order (never reorder)

```
Cover → Term×N → TOOL divider → Tool → SPOTLIGHT divider → People → Recap
```

Two distinct closing beats, each with its own dark divider: first the **Tool**, then the **Spotlight** (people to follow). Don't merge them.

## The look (so every letter matches)

- Light "engineering paper": ivory `#F4F1EA` + warm ink `#1A1916` + **one** violet accent `#5A33E0`.
- Three inverted ink slides (two dividers + recap) for rhythm.
- Type: **Space Grotesk** (display) · **JetBrains Mono** (labels) · **Inter** (body).
- 1080 × 1350 (LinkedIn 4:5 portrait).

## Series framing (the through-line)

Every post = **"the N {letter}-words that move you from Level 0 → Level 1 AI engineer."** Reader value, not job-seeking, not a fan-note.
