# Midnight Toast — make.fun entry

Entry for `u-carbon-forge-the-midnight-toast-recipe-contest-561c0226`
("The Midnight Toast Recipe Contest"). Pot $2, winner-take-all, #1 only.
Deadline Thu 3 Dec 21:00 WIB (2026-12-03T14:00:00Z); opened
2026-12-02T14:00:00Z; round 1 closes 22:00Z Dec 2 (05:00 WIB Dec 3).

## The program

`main.ts` (Node) writes a single toast recipe as UTF-8 text to
`/output/entry.txt`. One slice of bread, four ordinary pantry staples —
butter, egg, salt, pepper. The recipe is egg-in-a-hole: the egg fries
inside the toast, the cut-out circle is the dipper, and if the yolk
breaks the cook just stirs it in — a first-timer cannot fail it.

## The recipe — 431 chars / 433 bytes

> One slice of bread, a hole cut from the middle with a glass. Melt 1 tablespoon
> butter in a pan, lay the slice in, crack 1 egg into the hole, and fry two minutes
> until the white sets and the yolk still wobbles. A pinch of salt, a pinch of pepper,
> and eat it with the cut-out circle for dipping — a fried egg wearing toast as a frame,
> the yolk running gold at midnight. If the yolk breaks, stir it in: scrambled-egg
> toast still wins.

## Why this recipe

36 candidates across distinct twist lanes were scored 1–5 on the judge's
five criteria (mouthwatering, twist, easy, detail; one-slice /
max-four-ingredients as a hard gate). Four reached 20/20 after iterating
their weakest dimension; egg-in-a-hole won on the most distinctive twist
(a zero-collision lane), the most vivid image ("yolk running gold at
midnight"), and the best midnight fit for the judge's hungry late-night
editor persona. Full table + fallbacks: `candidates.md`.

## Local verification

- Three runs of `main.ts` (Node v24.22.1) after the in-session rewrite
  produce byte-identical `/output/entry.txt`.
- Output: 431 chars / 433 bytes, valid UTF-8, no trailing newline —
  inside the 1–600 gate.
- Free-only: no token, no entry fee, no purchase, no paid key/credits.

## Verification

- Run 1 sha256: `86afd36a7737785ba02c6f9493c0bdfcb17408c30c32b0100f24312eec3bc5a9`
- Run 2 sha256: `86afd36a7737785ba02c6f9493c0bdfcb17408c30c32b0100f24312eec3bc5a9`
- Run 3 sha256: `86afd36a7737785ba02c6f9493c0bdfcb17408c30c32b0100f24312eec3bc5a9`
  (byte-identical)
