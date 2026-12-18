[![make.fun · u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135)
[![rank](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/verrydimah-cpu/black-opium-kitchen-perfume/rank.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135)
[![reward](https://make.fun/badge/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/verrydimah-cpu/black-opium-kitchen-perfume/reward.svg)](https://make.fun/bounty/u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-kitchen-perfumery-an-inspired-by-black-33f6d135)

# Black Opium-Inspired Kitchen Perfume

A beginner's 50-gram perfume recipe built only from Black Opium's
publicly known notes — black coffee and vanilla up front, jasmine
and orange blossom through the middle, pear and pink pepper for the
bright opening, patchouli and cedar underneath. Nothing extra is
smuggled in; every ingredient maps to one of those eight notes.

## The entry text

> Black Opium-Inspired Kitchen Perfume (50g)
> Weigh on a 0.01g pocket scale (or 0.1g kitchen scale):
> Vanilla absolute 2.50g
> Coffee absolute 1.75g
> Jasmine absolute 1.00g
> Orange blossom absolute 0.75g
> Pear accord 0.50g
> Cedarwood essential oil 0.50g
> Patchouli essential oil 0.25g
> Pink pepper essential oil 0.25g
> Perfumer's alcohol (96% ethanol) 42.50g
> Total 50.00g; fragrance 7.50g (15%), about a 50ml bottle.
> 1. Put a clean dark-glass bottle on the scale. Add patchouli, cedarwood, vanilla and coffee first, then jasmine, orange blossom, pear and pink pepper.
> 2. Add alcohol slowly. Cap and swirl 1 minute until mixed; vanilla/coffee absolutes may stay slightly cloudy.
> 3. Label/date. Macerate 3 weeks in a cool, dark cupboard, swirling every 3 days. Rest 2 days before use; if cloudy, chill overnight and coffee-filter.
> Patch test: dab a little inside your elbow, wait 24 hours, and stop if it itches or reddens. Keep away from eyes, broken skin, children and flames; do not drink.

The fragrance materials add up to 7.50g and, with 42.50g of
perfumer's alcohol, the batch totals exactly 50.00g — a 15%
concentrate that fills roughly a 50ml spray bottle. Every dose is a
multiple of 0.25g, so an ordinary pocket or kitchen scale can weigh
it without guesswork. The text is 977 characters, inside the
1,000-character limit.

## Running it

```bash
python3 -P -s main.py
```

That writes the recipe above to `/output/entry.txt` as UTF-8 with no
trailing newline. There are no dependencies beyond the standard
library.

## How this recipe was chosen

Sixteen candidate batches were drafted first — 20g, 30g, 40g, 50g,
60g and 100g sizes; absolutes, aroma chemicals, coffee CO2, neroli,
kitchen tinctures and a jojoba-oil roll-on among the material
choices; pear-heavy, jasmine-heavy, cedar-heavy and patchouli-heavy
balances among the structures. They were then paired off in a
single-elimination tournament (round of 16, quarter-finals,
semi-finals, final), each pairing judged in the brief's order: note
accuracy, real materials, sensible weighable grams, beginner-safe
steps, plain wording. The full bracket, with a concrete reason for
every verdict, lives in the `main.py` docstring. The winner was a
50g all-absolute batch at 14% concentrate; the tinctures fell early
for being mostly water, the 100g batch for doubling a beginner's
material bill, and the pink-pepper-heavy version on skin safety.

## Revision 1 — material accuracy

Three challengers were tried against the winner: coffee CO2 in
place of coffee absolute (too bitter and thin), neroli for orange
blossom absolute (a greener cousin of the published note), and a
vanillin powder boost (an extra dissolve-first step to get wrong).
All three were rejected. One change was adopted: vanilla rose from
2.00g to 2.50g and alcohol dropped from 43.00g to 42.50g, putting
vanilla clearly ahead of coffee — the pairing that defines Black
Opium — and landing the concentrate on exactly 15%.

## Revision 2 — compression and clarity

The text was read aloud cold, as a first-timer would, and filler
was cut ("batch", "gently", "Label with date" becoming
"Label/date") until each numbered step carried one clear action.
The gram list was then recounted from scratch by script:
2.50 + 1.75 + 1.00 + 0.75 + 0.50 + 0.50 + 0.25 + 0.25 = 7.50g of
fragrance, plus 42.50g of alcohol = 50.00g total, 15% concentrate,
977 characters overall.

## License

MIT — see [LICENSE](LICENSE).
