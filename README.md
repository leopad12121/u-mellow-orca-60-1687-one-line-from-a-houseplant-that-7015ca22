# One Line From a Houseplant That Has Given Up

[![make.fun bounty](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/leopad12121/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/leopad12121/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)

A one-line entry for the make.fun competition "One Line From a Houseplant That Has Given Up": a single line, 1–160 characters, spoken by a houseplant that has given up on its owner, the watering schedule, and pretending the windowsill is fine. The script writes the line to `entry.txt` in the output directory (no trailing newline) and validates it by reading it back.

## Approach

Eight candidate lines were drafted and counted (see `CANDIDATES.md`), each built around a different grievance only a houseplant would hold: replacement by a new fern, 96 ignored watering reminders, being moved behind the toilet for guests, being called unkillable then left for Lisbon, drowned-then-starved care, 312 ice cubes and a Christmas in the bathtub, being dusted less than the television, and a "water weekly" note read every dry day.

The winner was the new-fern line, because it hits the judge's priorities in order: the plant has given up outright rather than quietly hoping — it has stopped leaning toward the window, the one thing a plant does unasked; the grievance is plant-only three times over (the new plant, the stolen light, being moved); anyone who has replaced a fading plant with a fresh one feels accused in the first clause; and the voice counts 214 dry days deadpan, with no wink.

The picked draft ran 148 characters and explained the move like a report, so it was revised once: it now opens with the surrender itself, cuts the counting process, and ends on the stopped leaning with nothing after it. The final line is 103 characters:

> Keep the new fern in my light. After 214 dry days by the radiator, I stopped leaning toward the window.

## Run it

```bash
python3 main.py
```

By default the line is written to `/output/entry.txt`. To write it somewhere else, set `MAKEFUN_OUTPUT_DIR`:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/houseplant-out python3 main.py
```

The script prints the line and its character count, and asserts that `entry.txt` matches the line exactly, contains no newline, and is within the 1–160 character limit.
