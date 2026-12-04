# SKILL.md — Definition Card Banner Style

```
---
name: "definition-card"
description: "Use when the user gives a term and a one-line definition and wants a definition-card banner: a hand-inked editorial illustration of one visual pun beside the term, its phonetic spelling and the definition, in a snow white, ink and red palette."
---
```

## Purpose

This skill makes a definition-card banner in the style of finance-education explainers: one clever physical scene drawn in fine ink linework on the left, and a clean text block on the right. The style is a look to borrow, not a copy. Never reproduce any existing illustration, logo, mascot or brand name from reference sites. Every card is an original scene invented from the term.

## Input

- Term (required), for example "Bitcoin Halving"
- One-line definition (required)
- Phonetic spelling (optional; if missing, write a plain-English syllable breakdown)
- Optional flags: a size, `dark` for a dark variant

## Step 1 — Find the visual pun (before drawing)

1. Reduce the term to ONE core idea in five words or fewer.
2. Turn it into a literal, physical gag a ten-year-old would get. Examples: halving becomes a hand slicing a coin in half; inflation becomes a hand blowing up a balloon shaped like a banknote; liquidity becomes a hand pouring water from a jug into a coin-shaped glass.
3. One hero object plus at most one supporting prop. If it needs more, simplify.
4. Hands are the preferred characters: drawn as clean line art, partly cropped by the frame, entering from the edges. No faces, no real or recognisable people.
5. State the metaphor in one line before drawing so the user can redirect.

## Step 2 — Composition

- Default canvas 1200×800 (3:2). Alternates: 1200×630 (OG), 1080×1080.
- Solid single-colour background filling the whole frame. No gradients, textures, borders or vignettes.
- Left 55% holds the illustration. The hero object is large, slightly off-centre, and may be cropped by the frame edge. Hands enter from the top or the bottom corners.
- Right 45% holds the text block, vertically centred, with generous margins.
- A tiny brand mark or site name may sit bottom-centre, small and in ink. Optional.

## Step 3 — Rendering rules

- Fine, hand-drawn ink outlines in #171615, roughly 2 to 3px at 1200 wide, slightly varied weight, rounded ends. Interior detail lines thinner, about 1.5px.
- Objects are filled in flat tonal shades from the palette (see colour rules). Use two or three tones per object: a light face, a mid face and a dark shadow side.
- Hands and other characters are linework only, with a very light or no fill, so they feel like editorial pen drawings and the hero object stands out.
- Detail patterns only where they tell the story: stitched dashes around a coin edge, grain on a bill, ruling on paper.
- Shadows are flat and hard-edged, a darker tone of the object colour, falling down-right. No blur.
- No photo elements, no 3D renders, no glossy gradients, no glassmorphism, no emoji, no stock icons.

## Step 4 — Colour (use ONLY these four hex codes)

- Snow White #FFFAFA — the background
- Ink #171615 — outlines, hand linework and all text
- Signal Red #D40016 — highlights and the one standout detail on the hero object
- Deep Wine #6E0A12 — shadow sides, dark shading and secondary areas

Rules:

- No other colours, including no greys. Lighter or softer tones come from thin ink hatching or by letting the white show through.
- Red is an accent, never the background. Signal Red should cover a small part of the picture; the pun object may carry Deep Wine as its main body colour.
- A dark variant may swap the background to Ink #171615, with Snow White for text and linework.

## Step 5 — Text block

- Term: bold geometric sans-serif (Poppins Bold or similar), around 64px at 1200 wide, Ink #171615, sentence case, up to two lines.
- Phonetic spelling: italic serif or light sans, about 26px, Ink at reduced weight, in square brackets, for example \[ˈbit-ˌkȯin ˈhä-viŋ\]. Place it directly below the term.
- Definition: regular sans-serif, about 34px, Ink, line height 1.3, maximum 3 lines, left-aligned.
- Optional: underline or small marker of the term in Signal Red. Never more than one red text touch.

## Step 6 — Reference images

If reference images are in an `assets` folder next to this file, study them for line quality, hand posture, cropping and spacing only. Do not trace or recreate them. Colour always follows Step 4, not the reference.

## Step 7 — Output

- Build one self-contained SVG at the chosen size, with a viewBox matching the canvas, then offer PNG and WebP exports.
- Name the file `definition-<slug-of-term>.svg`.
- After the image, give a four-line summary: the visual pun used, the palette use, the text shown, and one alternative pun to try.

## Quality check before handing over

- Can someone guess the term from the image alone?
- Is it one idea, not a collage?
- Are only the four palette colours used?
- Are the hands linework only, with fine ink outlines throughout?
- Is the text block readable, with the term, phonetic spelling and definition in that order?
- Is it clearly different from the previous card (a new object and gag, not the same scene recoloured)?
- Nothing copied from any reference site: no logos, brand names or recreated scenes.
