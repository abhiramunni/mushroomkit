# MushroomKit — Grow Mushrooms at Home, Bag by Bag

A free, single-file web app for planning a home mushroom grow in India: how much straw, spawn and water a batch needs, how many bags to pack, when it should fruit, and what each kilo really costs.

**Live:** https://abhiramunni.github.io/mushroomkit/

## What it does
- **Four mushrooms** — Grey Oyster, Pink Oyster, Milky (with casing) and Shiitake, each with its temperature/humidity range, colonisation, pinning and first-harvest days, cycle length and biological efficiency.
- **Recipe card calculator** — dry substrate (1–25 kg), spawn rate (5–15% of dry weight) and wet kilos per bag give water held at ~65% moisture, wet substrate weight, spawn kilos, bags to pack, expected fresh harvest, a 50/30/20 flush split, batch cost, cost per kilo and the same weight at market price. All prices editable in ₹.
- **Grow timeline** — pick the inoculation day and get dated milestones: inoculate, fully white, first pins, first harvest, cycle end. A five-act stage ribbon (pasteurise → spawn run → pinning → fruiting → next flushes) follows the selected mushroom.
- **Batch journal** — log batches (species, date, bags), see today's stage and progress through the cycle, add harvest weights in grams, delete batches. Two samples included; remove them any time.
- **Conditions checker** — temperature and humidity sliders with a plain-words verdict for the selected mushroom (too cold / too warm / too dry / too wet / just right).
- **Care & rescue** — 8-step grow-day checklist with progress, 6 troubleshooter cards (green mould, no pins, long stems, dry caps, gnats, sour smell), 6 plain-language guides, a 6-question grower's quiz with saved best score, copyable plan, 3-step onboarding coach, cinematic intro (tap to skip, quick on return), two-tap erase.
- **Safety first** — only eat mushrooms grown from bought, labelled spawn; never eat wild mushrooms identified from photos.

## Hand-checked examples
- Default Grey Oyster, 5 kg dry straw, 10% spawn, 3 kg wet bags: wet substrate 5 ÷ 0.35 = **14.3 kg** (9.3 litres of water held), spawn **0.5 kg**, packed 14.8 kg → **5 bags**. Expected harvest at 80% biological efficiency = **4.0 kg** (flushes 2.0 / 1.2 / 0.8 kg).
- Cost at spawn ₹120/kg, straw ₹20/kg, bags ₹15: ₹60 + ₹100 + ₹75 = **₹235**, i.e. **₹59/kg**. The same 4 kg at a ₹200/kg market price is ₹800 — **₹565** better than buying, if the batch fruits as planned.
- Milky at the same 5 kg: 60% efficiency → **3.0 kg**, first harvest day 30. Pink Oyster: 70% → **3.5 kg**, day 17.

## How the maths works
Wet substrate = dry ÷ (1 − 0.65) for ~65% moisture. Spawn = dry × spawn rate. Bags = ceil((wet + spawn) ÷ wet kilos per bag). Expected fresh yield = dry × biological efficiency, split 50/30/20 across three flushes. Stage and dates come from each species' typical home-growing day counts.

## Tech
One self-contained `index.html` (no backend, no signup, localStorage only), Fraunces + Inter, warm editorial palette (ivory paper, espresso ink, terracotta/amber/bronze), AI-generated photography with slow Ken Burns drift. QA: 53/53 headless jsdom assertions, `node --check` clean, zero uncaught JS errors, no pictographic emoji.

## Licence
MIT — see `LICENSE`.
