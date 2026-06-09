# AI Glossary Carousel — Master Build Spec (general, letter-agnostic)

> Paste this whole document into any capable model (or hand it to a developer) together with **one letter's content** (filled into §9). It reproduces the series template at pixel parity — only the content changes between letters. Every number is authoritative: copy literally. Units are CSS pixels at the deck's native size (do **not** rescale; the runtime handles fit-to-viewport).
>
> Notation: `{LETTER}` = the letter being built (A…Z). `{N}` = number of term slides. `{TOTAL}` = total slide count. `{NEXT}` = the following letter. Anything labelled *"example"* is illustrative — replace it with the current letter's real content.

---

## 0. What you are building

A LinkedIn portrait carousel that teaches the AI/ML glossary one letter at a time. Theme: **"the {N} {LETTER}-words that move you from Level 0 → Level 1 AI engineer."** Not job-seeking, not a fan-note — reader value.

- **Canvas:** 1080 × 1350 px per slide (LinkedIn 4:5 portrait). Fixed size.
- **Slide order & count (always this structure):**
  1. Cover ×1
  2. Term slides ×{N}
  3. Tool divider ×1
  4. Tool ×1
  5. Spotlight divider ×1
  6. People ×{P} (ONE slide per person)
  7. Recap ×1

  → `{TOTAL} = {N} + {P} + 5`. (Derive from the letter's term count {N} and people count {P}; never hard-code.)
- **Runtime:** each slide is a direct-child `<section>` of a `<deck-stage width="1080" height="1350">` web component (`deck-stage.js`), which scales/letterboxes and handles nav. Don't hand-roll scaling. If the target has no `deck-stage.js`, build an equivalent fixed-size canvas + scale-to-fit wrapper with nav controls **outside** the scaled element.
- **Output:** a single self-contained `index.html` referencing `deck-stage.js`, the fonts, and an `assets/` folder (tool logo + person photo).

---

## 1. Fonts (load exactly these)

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
```

| Role | Family | Used for |
|------|--------|----------|
| **Display** | Space Grotesk | Mega letter, terms, tool/person names, divider & recap headlines |
| **Mono / labels** | JetBrains Mono | All-caps kickers, tags, expansions, taglines, page counters, diagram labels |
| **Body** | Inter | Definitions, paragraphs, pills, card copy |

---

## 2. Design tokens (`:root`)

```css
:root {
  --paper:        #F4F1EA;   /* warm ivory page bg */
  --paper-card:   #FBFAF6;   /* lighter card/surface */
  --ink:          #1A1916;   /* warm near-black text + inverted bg */
  --ink-2:        #3C3933;   /* secondary ink (definitions) */
  --muted:        #6E6A60;   /* tertiary text */
  --dim:          #9C968A;   /* faintest labels */
  --line:         rgba(26,25,22,0.12);   /* hairline borders */
  --line-strong:  rgba(26,25,22,0.24);   /* stronger borders */
  --accent:       #5A33E0;   /* the one violet accent */
  --accent-ink:   #43249E;   /* darker violet for text on paper */
  --accent-soft:  rgba(90,51,224,0.08);  /* accent fills */
  --accent-line:  rgba(90,51,224,0.32);  /* accent borders */
  --pad:          96px;      /* global page margin (left/right of all content) */
  --radius:       22px;      /* card radius */
}
/* Accent-on-dark (inverted slides only): use #A98BFF (violet-300) and
   #C9B6FF (violet-200) instead of --accent, which is too dark on ink. */
```

**One-accent rule:** violet is the *only* hue. Everything else is paper / ink / grey. Never introduce a second color. (If you ever theme letters by hue, change only the four `--accent*` values + the two on-dark violets — nothing else.)

---

## 3. Universal slide chrome

Every `<section>`:
```css
section {
  position: relative; width: 1080px; height: 1350px;
  background: var(--paper); color: var(--ink); overflow: hidden;
  font-family: 'Inter', sans-serif; letter-spacing: -0.01em;
}
```

### 3a. Dot-grid texture (`section::before`)
```css
section::before {
  content:""; position:absolute; inset:0; pointer-events:none;
  background-image: radial-gradient(rgba(26,25,22,0.06) 1.2px, transparent 1.2px);
  background-size: 30px 30px; background-position: -1px -1px;
  mask-image: radial-gradient(ellipse at 50% 35%, black 0%, black 45%, transparent 85%);
  -webkit-mask-image: radial-gradient(ellipse at 50% 35%, black 0%, black 45%, transparent 85%);
}
/* Inverted slides override the dot color to rgba(255,255,255,0.07). */
```

### 3b. Top bar — `top:64px; left/right:96px`
Flex space-between, JetBrains Mono **14px**, `letter-spacing:0.16em`, UPPERCASE, color `--muted`.
- **Left "brand":** `[levelmark] LETTER {LETTER} · {SECTION FAMILY}` — the family label changes per slide (see §4 menu).
- **Right "counter":** e.g. `TERM 01 / {N}` (bold the number via `<b>`, color `--ink`).

### 3c. Bottom bar — `bottom:64px; left/right:96px`
Flex space-between, JetBrains Mono **13px**, `0.16em`, UPPERCASE, color `--dim`.
- **Left:** page number `NN / {TOTAL}`.
- **Right "swipe":** `Next` (cover uses `Swipe`) + a 16×16 arrow SVG:
  `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 12h14M13 6l6 6-6 6"/></svg>`

### 3d. Levelmark (the "level-up" glyph)
Three rising bars, width **5px**, `gap:3px`, heights **8 / 14 / 20px**; bars 1–2 = `--ink`, bar 3 = `--accent` (on dark: `#A98BFF`). Appears in every top-bar brand and the cover chip.

### 3e. Inverted slides (`section.invert`)
`background: var(--ink); color: var(--paper)`. Used for **exactly three** slides — the two dividers + the recap — for rhythm. Dot texture, bars, and levelmark recolor to light / violet-300 as noted.

---

## 4. Slide-by-slide layout

All `left/right` insets = `--pad` (96px) unless stated. Coordinates are from the top-left of the 1080×1350 section.

**Section-family label menu** (top-bar brand suffix; pick the one that fits each term, in order): `FOUNDATIONS · LEARNING · ALIGNMENT · INFERENCE · RETRIEVAL · AGENTS · EVALUATION · DATA · INFRASTRUCTURE`. Dividers/tool/people/recap use `SECTION 02 · TOOL · SPOTLIGHT · SECTION 03 · RECAP` as shown below.

### SLIDE 1 — COVER  (`.cover`)
| Element | Spec |
|---|---|
| Mega letter | `position:absolute; top:33%; left:50%; translate(-50%,-50%)`. Space Grotesk **700**, **560px**, `line-height:0.8`, `letter-spacing:-0.04em`, color `--accent`, `z-index:1`. Content = `{LETTER}`. |
| Paper scrim | `left/right:0; bottom:0; height:660px; z-index:2`. `linear-gradient(to top, var(--paper) 46%, rgba(244,241,234,0.92) 64%, transparent 100%)`. Keeps the headline legible over the letter. |
| Brand (top-left) | `top:64px; left:96px`. levelmark + `AI GLOSSARY · A→Z`. |
| Tag (top-right) | `top:64px; right:96px`. `LETTER {LETTER}`. |
| Headline block | `bottom:200px; left/right:96px; z-index:4`. |
| · Chip | inline-flex `gap:10px`, JetBrains Mono **15px** `0.14em` UPPERCASE, color `--accent-ink`, bg `--accent-soft`, border `1px --accent-line`, `padding:9px 16px`, `border-radius:999px`, `margin-bottom:30px`. Content: levelmark + `LV.0 → LV.1 · AI ENGINEER`. |
| · H1 | Space Grotesk **700**, **84px**, `line-height:1.0`, `letter-spacing:-0.03em`, color `--ink`, `max-width:880px`, `text-wrap:balance`. `<em>` spans → color `--accent`, `white-space:nowrap`. Copy pattern: "The {N} {LETTER}'s that move you from *Level 0 → 1* AI engineer." |
| · Sub-p | `margin-top:26px`, Inter **24px**, `line-height:1.5`, color `--muted`, `max-width:760px`. `<b>` → `--ink`. Name-drop 2–3 marquee terms + tease the tool. |

### SLIDES 2…({N}+1) — TERM  (`.concept`)
Order terms **foundations → modern → agents → eval → infra**. Counter = `TERM nn / {N}`; brand family from the menu above.

| Element | Spec |
|---|---|
| Body | `top:168px; left/right:96px; z-index:3`. |
| Tag | inline-flex `gap:10px`, JetBrains Mono **14px** `0.16em` UPPERCASE, color `--accent-ink`, border `1px --accent-line`, bg `--accent-soft`, `padding:9px 16px`, `border-radius:999px`, `margin-bottom:30px`. Content: `Full Name <span class="fam">· family</span>` (`.fam` = `--dim`). |
| Term | Space Grotesk **700**, **132px**, `line-height:0.9`, `letter-spacing:-0.04em`, color `--ink`. Size by length: default **132px** (acronyms) · `.smaller`=**104px** (~5-7 chars) · `.smallest`=**80px** (long / multi-word). |
| Expansion | `margin-top:16px`, JetBrains Mono **22px** **500**, color `--muted`. A terse formula/flow (example: `retrieve · augment · generate`). |
| Definition | `margin-top:30px`, Inter **500**, **26px**, `line-height:1.42`, `letter-spacing:-0.008em`, color `--ink-2`, `max-width:912px`, `text-wrap:pretty`. Paste the glossary's **FULL `explanation` text VERBATIM** (do not paraphrase or shorten); the small type is sized so the complete 2-3 sentence definition fits. Wrap ONE key phrase in `<span class="hl">` → color `--accent-ink`, **600**, underline via `background-image:linear-gradient(transparent 66%, rgba(90,51,224,0.16) 66%)`. |
| USED IN | `left/right:96px; bottom:548px; z-index:3`. Label JetBrains Mono **13px** `0.2em` UPPERCASE `--dim`, `margin-bottom:16px`. Pills: flex `gap:12px`, `max-width:860px`. Each pill: `padding:12px 20px`, border `1px --line-strong`, `border-radius:999px`, bg `--paper-card`, color `--ink-2`, **20px** **500**, with a leading **7px** `--accent` dot. Use 3 pills. |
| Diagram | `left/right:96px; bottom:158px; height:322px; z-index:2`. See §5. |

### TOOL DIVIDER (`.divider.invert`) — Section 02
Counter `TOOL`; brand `LETTER {LETTER} · SECTION 02`.
| Element | Spec |
|---|---|
| Wrap | `position:absolute; inset:96px; flex column; justify-content:center; z-index:3`. |
| Eyebrow | JetBrains Mono **17px** `0.2em` UPPERCASE, color `#A98BFF`, `margin-bottom:28px`. `↓ up next · tool`. |
| H2 | Space Grotesk **700**, **128px**, `line-height:0.94`, `letter-spacing:-0.035em`, color `--paper`. `Tool<br/><em>next.</em>` (`<em>` = `#A98BFF`). |
| P | `margin-top:40px`, **32px** **400**, `line-height:1.4`, color `rgba(244,241,234,0.72)`, `max-width:740px`. `<b>` = `--paper`. Pattern: "Beyond the {N} {LETTER}-words — the one tool the whole {LETTER}-stack quietly runs on." |
| Rule | `margin-top:44px; width:120px; height:4px; border-radius:2px; background:#A98BFF`. |
| Ghost letter | `bottom:96px; right:96px`. Space Grotesk **700**, **200px**, `line-height:0.8`, color `rgba(169,139,255,0.14)`, `z-index:2`. Content = `{LETTER}`. |

### TOOL SLIDE (`.tool`)
Brand `LETTER {LETTER} · TOOL`; counter `TOOL 01 / 01`.
| Element | Spec |
|---|---|
| Body | `top:168px; left/right:96px; z-index:3`. |
| Kind chip | same recipe as Term tag (accent-ink / accent-soft / accent-line, 14px, `margin-bottom:30px`). The tool's category (example: `In-memory data store`). |
| Name | Space Grotesk **700**, **134px**, `line-height:0.9`, `letter-spacing:-0.04em`, color `--ink`. |
| Tagline | `margin-top:14px`, JetBrains Mono **22px**, color `--muted`. Terse capability list. |
| What | `margin-top:48px`, Inter **500**, **33px**, `line-height:1.38`, color `--ink-2`, `max-width:580px`. `.hl` = `--accent-ink` **600**. |
| Logo slot | `top:188px; right:96px; width:330px; height:132px`. `border-radius:20px`, border `1px --line`, bg `--paper-card`, soft shadow. `<img>` `object-fit:contain; padding:26px 32px`. Put the tool's official logo in `assets/`. |
| Card | `left/right:96px; bottom:200px`. border `1px --line`, `border-radius:22px`, bg `--paper-card`, `box-shadow:0 18px 40px -28px rgba(26,25,22,0.5)`, `padding:40px 44px`. Two rows × two columns (`gap:40px`, first row `margin-bottom:28px`). Each col: `<h4>` JetBrains Mono **12px** `0.2em` UPPERCASE `--accent-ink` + `<p>` **23px** **500** `--ink-2`. Suggested columns: **What it is / Why devs use it / In AI stacks / Pairs with.** |

### SPOTLIGHT DIVIDER (`.divider.invert`) — Section 03
Identical mechanics to the Tool divider, with: counter `SPOTLIGHT`; brand `LETTER {LETTER} · SECTION 03`; eyebrow `↓ up next · people to follow`; H2 `Spotlight<br/><em>next.</em>`; P pattern: "The <b>high-signal, low-noise</b> people worth a follow to keep your {LETTER}-stack current."

### PEOPLE SLIDES (`.tool.creator`) — ONE slide per person
Brand `LETTER {LETTER} · SPOTLIGHT · PEOPLE`; counter `PERSON nn / {P}`. **Give every creator/channel its own slide** (do not grid them). Reuses `.tool` layout with these overrides:
- **Name**: `.creator .name { font-size:78px; max-width:600px; }`; add class `long` (`58px`) for long full names.
- **Bio paragraph** (`.creator .what`, `25px`, `max-width:600px`): the person's **FULL glossary explanation VERBATIM**, one `<span class="hl">` phrase.
- **A real human → round photo avatar**: `.avatar` `top:176px; right:96px; width:220px; height:220px; border-radius:50%`, `<img object-fit:cover>`.
- **A brand / channel (a logo, not a face) → SQUARE tile**: `.avatar.brand` (`border-radius:34px`, dark fill, `<img object-fit:contain>`). Never crop a logo into a circle.
- Kind chip: `High-signal, low-noise`. Tagline: `{platform} · @{handle}` (most-active handle). Card: one row, **Find them / Best for**.

### RECAP (`.recap.invert`) — last slide
| Element | Spec |
|---|---|
| Head | `top:150px; left/right:96px; z-index:3`. H2 Space Grotesk **700**, **84px**, `line-height:0.98`, `letter-spacing:-0.035em`, `--paper`; `<em>`=`#A98BFF`. Sub `margin-top:20px`, **23px**, `rgba(244,241,234,0.68)`, `max-width:760px`. |
| Grid | `top:388px; left/right:96px`. `grid-template-columns:repeat(2,1fr); gap:12px`. One item per term + a `.tool` item for the tool + a `.tool` item for the person (use `grid-column:span 2` for full-width rows, e.g. an odd last term, the tool, the person). Item: border `1px rgba(244,241,234,0.14)`, `border-radius:14px`, `padding:17px 20px`, bg `rgba(244,241,234,0.04)`, baseline-aligned. `.n` JetBrains Mono **13px** `#A98BFF` `min-width:26px`; `.t` Space Grotesk **25px** **600** `--paper`; `.d` **14px** `rgba(244,241,234,0.5)` mono, pushed right. `.tool` variant: border `rgba(169,139,255,0.4)`, bg `rgba(169,139,255,0.08)`, `.t` color `#C9B6FF`. |
| CTA | `bottom:130px; left/right:96px`. Flex space-between, `border-top:1px rgba(244,241,234,0.16)`, `padding-top:32px`. Left: Space Grotesk **34px** **600** ("Save it. Share it. See you for {NEXT}.") + `.hint` **15px** mono UPPERCASE `0.18em` `rgba(.5)`. Right "next" button: inline-flex `gap:16px`, `padding:18px 26px`, `border-radius:14px`, bg `--accent`, color `#fff`, **22px** **600**, with a big `.S`-style glyph (Space Grotesk **700**, **30px**) showing `{NEXT}`. |

---

## 5. Diagrams (one per term)

Each term gets a small schematic inside a framed card. **Prefer the glossary's real diagram image when one exists; otherwise build it from divs.**

- **Real image** (`photo_path` / a diagram-style `logo_path` in the glossary): use `<div class="frame img"><img …></div>` — white tile, image `object-fit:contain` with padding. For a dark-background image add `.dark` (`<div class="frame img dark">`) so it reads as intentional.
- **Built from divs** (no image): same frame with the blueprint grid.

- **Frame:** fills the diagram box. `border-radius:22px`, bg `--paper-card`, border `1px --line`, `box-shadow:0 18px 40px -28px rgba(26,25,22,0.5)`, `overflow:hidden`. Inner blueprint grid via `::before`: crossed 1px lines at `40px` spacing, `rgba(26,25,22,0.05)`, radial-masked at center. Caption `.label` bottom-right: JetBrains Mono **12px** `--dim` UPPERCASE.
- **Node:** `background:#FFF`, border `1px --line-strong`, `border-radius:13px`, JetBrains Mono **14px**, `box-shadow:0 3px 10px -6px rgba(26,25,22,0.4)`. Variants: `.accent` (border `--accent`, bg `--accent-soft`, text `--accent-ink`), `.muted` (text `--muted`). Position absolutely inside the frame.
- **Arrow:** `height:2px`, `background:var(--accent)`, `opacity:0.55`, with a rotated `::after` chevron head. Horizontal connectors between nodes.
- **Pick the pattern from the concept's *shape*, not its name:**
  | Concept shape | Diagram |
  |---|---|
  | Sequence / recurrence | unrolled nodes left→right + a "memory"/loop arc |
  | Pipeline / multi-stage process | node chain with one highlighted (`.accent`) stage |
  | Loop / agent cycle | 3-node ring with a return arrow + "↺ loop" label |
  | Math function | tiny plotted axis with the curve |
  | Scores / metrics | labeled bar columns with values |
  | Structured data / table | a mono grid with header + rows |
  | Fan-out / distribution | one primary → multiple replicas |

Keep diagrams literal and legible at thumbnail size — they are the visual payoff of each term.

---

## 6. Content sourcing (don't invent terms)

1. Pull terms from the **newest** glossary source. Each letter provides `tech_words`, a **tool**, and a **creator**.
2. Cross-check older versions — newer ones sometimes add terms a prior carousel cut. Include the additions.
3. Order: foundations → modern → agents → eval → infra.
4. Definitions and bios: paste the glossary's **complete `explanation` text VERBATIM** — never paraphrase, shorten, or invent. Highlight the single most load-bearing phrase. (If a glossary entry is empty or corrupted, flag it rather than inventing copy.)
5. **No em dashes** anywhere in the copy — use commas, colons, or periods instead.
6. Verify the tool's real positioning and each person's real, current handle before shipping.

---

## 7. Posting strategy ("post acc")

- **On the slide:** the creator's most-active handle (whichever platform they post on most).
- **In the caption (LinkedIn):** @-mention the creator's **LinkedIn** profile (the notification can boost reach). Keep raw external links **out** of caption text — LinkedIn throttles off-platform links; handles live in the image.
- **Framing:** reader value, not fan-note — "half of going 0 → 1 is following the right people."

---

## 8. Vocabulary rule (don't break it)

Two **distinct** closing sections, each with its **own** divider, in this order:
1. **Tool** divider → **Tool** slide.
2. **Spotlight** divider (kicker "people to follow") → **People** slide.

Never collapse them into one divider, and never let "tool / creator / spotlight" compete as labels for the same slide.

---

## 9. Fill-in-the-blank prompt (hand this to the model, one letter at a time)

> Build the **{LETTER}** carousel of my AI-glossary LinkedIn series, following the Master Build Spec verbatim (tokens, coordinates, radii, type scale, chrome, diagrams, vocabulary rule). 1080×1350 per slide, `deck-stage.js`, light ivory + ink + one violet accent, three inverted ink slides (two dividers + recap). Total slides = {N} terms + {P} people + 5. No em dashes anywhere.
> - **Letter:** {LETTER}    **Next letter (recap CTA):** {NEXT}
> - **Terms (ordered foundations→infra), for each:**
>   - full name · family label · the term/acronym · mono expansion · the **full glossary definition VERBATIM** · the phrase to highlight · real diagram image filename OR a diagram shape to build (from §5) · 3 "used in" pills
> - **Tool:** name · category(kind chip) · tagline · one-line "what" + phrase to highlight · 4 card columns · logo filename in assets/
> - **People ({P}), ONE slide each:** name · most-active platform + @handle · the **full glossary bio VERBATIM** · photo filename (or logo filename if it's a brand/channel → square tile) · find-them · best-for
> Output one self-contained `index.html` + the `assets/` list. Use real images where the glossary has them, build the rest from divs. Keep all type ≥ the sizes in the spec. Verify every handle is real and current. Number footers `NN / {TOTAL}` and counters per section.
