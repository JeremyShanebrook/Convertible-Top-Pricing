# Price overrides — Dec 1, 2026 (v1.0.2)

## What happened

The Dec 1, 2026 monthly price refresh flagged one Robbins sample at
+3.92% and one GAHH sample at +14.41% while all other samples were flat.
A targeted re-check repeated both outliers exactly. Both were identified
and verified as real price rises (not misreads):

- Robbins 1961–62 Corvette top 2053WT KV PWB: $612 → $636 (+$24),
  verified on the Robbins product page itself.
- GAHH Aston Martin Vantage German A5 canvas 150-23-40020-04
  (Green-Black): $4,336 → $4,961 (+$625), confirmed by two identical
  refresh-task reads plus a retailer cross-check (Perfect Fit Bordeaux
  $4,216.85 = exactly 85% of $4,961). The direct gahh.com page read
  was 403-blocked, so this one rests on the reads and the cross-check.

Jeremy confirmed colors do not change the price — a top can be ordered
in any color at the same price; the color option exists only to give the
correct part number. So the price is per part/material tier, not per
color. He approved pushing all 8 affected rows in one bundled v1.0.2
update (version bump + price fix together).

## Rows updated

### Robbins — 2053WT, 1961–62 Chevrolet Corvette, $612 → $636

| SKU | Material / color | Old | New |
|---|---|---|---|
| 2053WT KV PWB | Pinpoint Grain Vinyl / 1494 Perf White | $612 | $636 |
| 2053WT KV BKB | Pinpoint Grain Vinyl / 1042 Black | $612 | $636 |

### GAHH — 150-23-40020 German A5 canvas, 2006–15 Aston Martin V8/V12 Vantage, $4,336 → $4,961

| SKU | Color | Old | New |
|---|---|---|---|
| 150-23-40020-01 | 146 Black | $4,336 | $4,961 |
| 150-23-40020-02 | 147 Blue-Black | $4,336 | $4,961 |
| 150-23-40020-03 | 136 Java | $4,336 | $4,961 |
| 150-23-40020-04 | 150 Green-Black | $4,336 | $4,961 |
| 150-23-40020-05 | 143 Bordeaux | $4,336 | $4,961 |
| 150-23-40020-06 | 153 Titan Gray | $4,336 | $4,961 |

All 6 are heated-glass-window tops, 8.0 hrs labor. `price_as_of` and
`checked_date` on all 8 rows are "live site 2026-12-01" / "2026-12-01".

## NOT changed

The same part family's other material tiers stay at $4,336 — the rise
is per material tier (German A5), not per part number:

- GAHH Twillfast II/IV 150-23-40020-07 to -11 (5 rows) — $4,336,
  verified unchanged (retailer Twillfast price = 85% of $4,336).
- GAHH Sun-Fast G 150-23-40020N-05 to -07 (3 rows) — $4,336.

## Robbins book exception — DO NOT REVERT

The Robbins 2026 price book has NOT changed (still 2026 Price List,
REV071626, effective Mar 1, 2026 — checked Dec 1, 2026; no new catalog
exists). The $636 on the two 2053WT rows is a **live-site rise that
overrides the book price $612 on those rows only**. This is a one-row
exception to the standing book-wins-over-site rule, NOT a rule change.

**A future Robbins book re-import must NOT silently revert these two
rows to $612.** The rows carry `price_source` =
"live site 2026-12-01 (site rise overrides Robbins 2026 book $612;
book unchanged REV071626)" as the marker. If a re-import would
overwrite them, skip the 2053WT rows (or re-apply $636 after the
import) and flag it. If Robbins later publishes a new catalog, check
whether it lists 2053WT at $636 — if so, the exception closes and the
rows return to ordinary book pricing.
