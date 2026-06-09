# PROMPT — generate one letter of the carousel

Use this with any capable AI. **Step 1:** fill in the Content Sheet below. **Step 2:** paste the Instruction + the filled sheet + the contents of `Build Spec.md` (and, if the model can take files, `template.html` and `deck-stage.js`) into the model.

---

## Instruction (paste verbatim)

> Build the **{LETTER}** carousel of my AI-glossary LinkedIn series, following the attached **Build Spec** verbatim — every design token, coordinate, radius, type size, chrome rule, diagram recipe, and the vocabulary rule. Start from `template.html`: keep all CSS unchanged, replace every `{{TOKEN}}`, and duplicate the TERM `<section>` once per term in the order given.
>
> Hard requirements:
> - 1080×1350 per slide; each slide a direct-child `<section>` of `<deck-stage width="1080" height="1350">`; end with `<script src="deck-stage.js"></script>`.
> - Fixed slide order: cover → terms → TOOL divider → tool → SPOTLIGHT divider → people → recap. Total = (#terms + 6).
> - Three inverted (`.invert`) ink slides only: the two dividers + the recap.
> - Build **every** term diagram from divs (nodes + arrows), choosing the pattern from the concept's shape per the spec's diagram table. No images in diagrams.
> - Size each term: default 150px, `.smaller` (118px) for ~5–7 chars, `.smallest` (100px) for long words.
> - Each definition is ONE plain-English sentence with exactly one `<span class="hl">` phrase.
> - Footers read `NN / TOTAL`; section counters as in the spec.
> - Reference the tool logo and person photo as `assets/<file>` (I'll supply the images).
> - Verify the person's handle is real and current before finalizing.
>
> Output a single self-contained `index.html` plus a list of the `assets/` files I need to drop in.

---

## Content Sheet (fill this in)

```
LETTER:            {e.g. S}
NEXT LETTER:       {e.g. T}          # shown on the recap CTA
COVER TEASE:       {2–3 marquee terms to name-drop in the cover subline}

TERMS  (in order foundations → modern → agents → eval → infra):
  1. term:         {acronym / word}
     full name:    {expanded name}
     family:       {FOUNDATIONS | LEARNING | ALIGNMENT | INFERENCE | RETRIEVAL | AGENTS | EVALUATION | DATA | INFRASTRUCTURE}
     expansion:    {terse formula / flow, e.g. "retrieve · augment · generate"}
     definition:   {one plain-English sentence}
     highlight:    {the single phrase to wrap in .hl}
     diagram:      {sequence | pipeline | loop | function | scores | table | fan-out}
     used in:      {three short tags}
  2. … (repeat per term)

TOOL:
  name:            {e.g. Redis}
  category:        {kind-chip text, e.g. "In-memory data store"}
  tagline:         {terse capability list}
  what:            {one sentence} | highlight: {phrase}
  card columns:    What it is / Why devs use it / In AI stacks / Pairs with
  logo file:       assets/{file}.png

PERSON:
  name:            {e.g. Rohan Paul}
  platform+handle: {most-active platform + @handle, e.g. X · @rohanpaul_ai}
  what they post:  {one sentence} | highlight: {phrase}
  card columns:    What they post / Why follow / Find them / Best for
  photo file:      assets/{file}.png
  LinkedIn URL:    {for the caption @mention — NOT shown on the slide}
```

---

## Tips for choosing content

- Pull terms from the **newest** glossary source; cross-check older versions for terms a prior post cut, and include them.
- Pick the diagram type from the concept's *shape*, not its name (a loop is a loop whether it's "ReAct" or something else).
- Keep definitions jargon-free — if a smart non-specialist couldn't parse it in one read, simplify.
- The tool and person are the payoff; choose ones genuinely central to that letter's stack.
