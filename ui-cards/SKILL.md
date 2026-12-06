---
name: ui-cards
description: Design, review or fix UI cards (pricing cards, listing/browse cards, dashboard stat cards, booking forms, blog grids). Use when building or critiquing any card-based layout, when a UI "feels messy", when choosing border radius/padding, nesting cards, or deciding between a card grid and a list/table.
---

# UI cards: 7 rules + the CSS that goes with them

A card = everything about ONE thing, grouped so it can be scanned and acted on. Use these rules in order when designing or reviewing.

Source: "The Easy Way to Fix Messy UIs" by Sajid (https://www.youtube.com/watch?v=FAGDMbL5SHQ, 2 Dec 2026). Studied from the audio transcript plus frame-by-frame review. Snippets marked (on screen) are shown in the video; the rest are standard implementations of what he describes.

## Quick test: is it a card?
- If the chunk still makes sense pasted on another page, it is a card. A menu or popover with rounded corners, shadow and border is NOT a card.
- A border or different background does not make something a card.

## Rule 1: Fix the layout before adding a box
- A box makes anything look organised, so it can hide a bad layout (e.g. a flat list of same-size labels with equal gaps).
- First give the content hierarchy and grouping (size, weight, spacing). If it reads as one unit without the box, the box is optional.
- Media with its own edge (thumbnail, photo) already defines the card: YouTube video cards have no box.

## Rule 2: Strongest card treatment goes to the most interactive element
- On a page, the thing users actually use (booking form, checkout) gets the strongest styling: lighter/different shade + shadow so it pops.
- Supporting info boxes get the weakest treatment (thin border only, just to separate).

## Rule 3: Pick radius and padding together
- Radius is a brand choice, not a size rule (Vercel ~6px, Stripe 8px on wide cards, Apple 28px on small tiles). Sharper = serious, rounder = friendly. Pick one scale and keep it.
- Nested cards: inner radius = outer radius - gap (padding). Same radius on both makes ugly uneven corners.
- The formula breaks when padding > radius (gives 0 or negative). Then just use a small fixed radius (8 or 12) because the corners are too far apart to compare.
- Big radius with small padding makes content poke into the corner. Start with padding >= radius.

- Shown in the video: radius 48 + padding 8 = content pokes into the corner; radius 48 + padding 48 = fine. Booking card example: radius 12, padding 24 (formula gives -12, so use a 12px floor).

```css
/* (on screen) inner radius: formula for small gaps, .75rem floor for big ones */
.card        { --outer-radius: 24px; --padding: 24px; border-radius: var(--outer-radius); padding: var(--padding); }
.card .inner { border-radius: max(.75rem, calc(var(--outer-radius) - var(--padding))); }

/* optional: Apple-style smooth (squircle) corners where supported */
.card { corner-shape: squircle; }
```

## Optical padding: trim line height
Equal padding on 4 sides still looks bigger on top/bottom because each text line's box is taller than its letters. Trim it:

```css
/* (on screen) trims each text line's box down to the letters */
.card :is(h1,h2,h3,h4,p,span) { text-box: trim-both cap alphabetic; }
```

## Rule 4: Answer the user's worry right beside the button
- Just before a click users get nervous ("am I paying now?", "hidden fees?").
- Put one short line directly under/next to the CTA: "You won't be charged yet" (booking), "Cancel anytime" (pricing), "No card needed" (sign-up).
- Kill the hidden-fee worry next to the price: "All fees included" (or show the breakdown: price, cleaning fee, service fee, taxes, total).
- Make the action card follow the scroll so the button is there the moment they decide:

```css
.booking-card { position: sticky; top: 24px; align-self: start; }
```

## Rule 5: For every field on a card, ask "would they still click without this?"
- Browse cards are not shrunken detail pages. If yes, delete the field.
- Let the image go edge to edge: remove padding from the image, keep it on text only, or drop the box entirely (the image edge holds the card) for more text room.
- Long titles truncate on one line with an ellipsis ("Three-bedroom mou..."); never let them overlap the rating.
- Always show a placeholder when the image is missing or loading ("No photo yet" box at the same size); never let content collapse. Fix the media box size with aspect-ratio (on screen: `aspect-ratio: 20 / 19;`).
- Empty states tell the truth: no ratings yet = "New", not "0 stars" and not hidden.
- Icons on top of media (bookmark, like): dark fill with white edge (or reverse), or inside a dark translucent circle, so they work on the brightest and darkest images.
- Whole card clickable but it has a button: a button cannot sit inside a link. Make the link cover the card and place the button above it:

```css
/* (on screen) */
.card { position: relative; }
.card a::after { content: ""; position: absolute; inset: 0; }
.card button { position: relative; z-index: 1; }
```

- Grid spacing: gap between rows larger than the gap between columns (about 2x, as YouTube does).

```css
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); column-gap: 16px; row-gap: 32px; }
```

## Rule 6: A card amplifies good design, it does not create it
For dashboard/SaaS stat cards:
1. Emphasise the one number users want with a small label above (REVENUE, $48,250) and context beside it (up 12.4% vs last month).
2. Put the secondary metrics in columns (MRR / CHURN / LTV), small caps label over a bold number.
3. Add a simple trend line under the main number.
4. Footer: "Updated 2 hours ago" left, action button ("View report") right.
5. Polish last: depth (lighter surface, soft shadow) and round corners.
Before = one paragraph "Revenue: $48,250 (up 12.4% vs last month). MRR: $4,100. Churn: 1.2%..." + button. Same data, no hierarchy.

## Rule 7: Cards for picking with eyes, rows for comparing or reading
- Choose by what the user is doing right now.
- Picking visually (thumbnails, covers, photos) = card grid.
- Comparing numbers (prices, flights) or reading names/titles = rows/table/list.
- Same items can switch: YouTube browse = grid, search = rows; Spotify albums = cards, songs = rows.

## Pricing cards (and any card set)
- Make the next step obvious before reading: one recommended plan gets a filled button (others outlined/ghost), a coloured border, and a lighter/different shade. Users then decide before reading a word.
- Keep things aligned when content lengths differ:

```css
/* button at the bottom of each card */
.plan { display: flex; flex-direction: column; }
.plan .cta { margin-top: auto; }

/* when items sit under the button, share rows across cards */
.plans { display: grid; grid-template-columns: repeat(3, 1fr); }
.plan  { display: grid; grid-row: span 5; grid-template-rows: subgrid; }
```

## Hierarchy across a set
Equal-size cards give no starting point (blog example: 4 equal cards). Use a bento layout: one big featured card, others smaller, so it is read first. Bigger cards can also switch layout (e.g. text beside image) using container queries:

```css
.card { container-type: inline-size; }
@container (min-width: 520px) { .card .body { display: grid; grid-template-columns: 1fr 1fr; } }
```

## Review checklist
- [ ] Does it hold together without the box? (Rule 1)
- [ ] Is the most interactive element the strongest card? (Rule 2)
- [ ] Radius from one brand scale; nested radius = outer - gap or a small floor; padding >= radius (Rule 3)
- [ ] Text boxes trimmed so padding looks even
- [ ] Worry answered next to every CTA; action card sticky on long pages (Rule 4)
- [ ] Every field passes "would they click without it?"; image placeholder; honest empty states; icons readable on any media; button not inside a link; row gap > column gap (Rule 5)
- [ ] Main number emphasised with context (Rule 6)
- [ ] Cards vs rows chosen by task (Rule 7)
- [ ] One clear recommended option; buttons/rows aligned (margin-top:auto or subgrid)
- [ ] One card made bigger to set reading order
