# Apogee 🚀

**A mobile-first trivia game** with 110 question categories and ~13,400 tiered answers — answer 7 category prompts, one answer each, against a 20-second clock. There are no wrong answers among valid ones, only **common or rare**: the rarer your answer, the more thrust you get.

Every point lifts your probe **10 km**. A perfect 700 points reaches **7,000 km — deep space**.

## How to play

- **7 prompts per launch, 20 seconds each.** Each prompt is a category ("Name a fruit"). Type one answer and hit **Ignite**.
- Valid answers land in one of **6 rarity tiers**: Common (+5), Frequent (+15), Uncommon (+30), Scarce (+50), Rare (+75), Legendary (+100).
- An unrecognised answer doesn't end the round: keep guessing until the clock runs out or you land a valid one. Close typos are forgiven ("bananna" still counts as banana).
- Climb through the zones: **Open Sky** (0–200 km) → **Stratosphere** (→1,000) → **High Orbit** (→4,000) → **Outer Reaches** (→6,000) → **Deep Space** (→7,000).
- **Unlimited launches** — every launch deals a fresh random hand of 7 prompts; stats track your launches and best altitude for the day.
- Share your flight log as an emoji grid.
- Every answer plays out as a real ascent: the camera follows the rocket up past the launch pad, clouds, airliners, weather balloons, the aurora, the ISS, satellites, the Moon, and into deep space.

## Running it

It's a single self-contained file — no build step, no dependencies.

- Open `index.html` in any browser, or
- Serve it: `python3 -m http.server` then visit `http://localhost:8000`, or
- Host it anywhere static (GitHub Pages works out of the box).

Works offline after first load (Google Fonts are the only external asset, with full fallbacks).
