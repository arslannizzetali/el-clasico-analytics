# El Clásico in the Messi era: 29 league Clásicos, 2005–2021

### ⬇ [Download the dashboard (single HTML file)](https://github.com/arslannizzetali/el-clasico-analytics/releases/latest/download/el-clasico-dashboard.html) · 🌐 [Open it online](https://arslannizzetali.github.io/el-clasico-analytics/)

Download, double-click, and browse all the results in your browser. The same file is also in this repo: [`el-clasico-dashboard.html`](el-clasico-dashboard.html).

A match-by-match tactical analysis of **29 Real Madrid – Barcelona La Liga matches** (November 2005 – April 2021),
set against 524 Barcelona league matches, the complete 2015/16 season and 7 Champions League finals, built from
StatsBomb's free event data. Every number traces back to individual events, and every claim comes with how sure we
can be about it.

## 👉 [Open the interactive dashboard](https://arslannizzetali.github.io/el-clasico-analytics/)

Four tabs: the Clásico, league context, special seasons and Champions League finals. Every table carries 90% bootstrap
intervals. **[One-page summary](docs/summary.md)**

[![Open the dashboard](docs/img/convergence.svg)](https://arslannizzetali.github.io/el-clasico-analytics/)

Data: [StatsBomb Open Data](https://github.com/statsbomb/open-data). Coverage follows Barcelona's league Clásicos, so
this is a study of these matches in that era, not of how football as a whole changed.

---

## Findings

### Key findings: the Clásico

| | 2005-09 | 2009-13 | 2013-17 | 2017-21 | Change [90% interval] |
|---|---|---|---|---|---|
| Barcelona: passes before an open-play shot | 5.0 | **11.1** | 8.8 | 7.0 | 2009-13 → 2017-21: −4.1 [−7.8, −0.7] |
| Real Madrid: passes before an open-play shot | **4.1** | 4.1 | 5.6 | **7.2** | 2005-09 → 2017-21: +3.1 [+1.6, +4.4] |
| Barcelona: PPDA (higher = less pressure) | 10.0 | **9.5** | 12.0 | **17.9** | 2009-13 → 2017-21: +8.4 [+6.0, +11.1] |
| Barcelona: balls stripped per 100 opponent controls | 8.6 | **10.1** | 6.3 | **5.0** | 2009-13 → 2017-21: −5.1 [−6.8, −3.5] |
| Real Madrid: press success (%) | 16.8 | **13.6** | 18.7 | **21.4** | 2009-13 → 2017-21: +7.8 [+4.6, +11.3] pts |

**1. The two styles converged.** Barcelona's build-up peaked under Guardiola (11 passes before a shot) and fell to 7;
Real Madrid went from direct play (4) to 7. Both changes hold under resampling.

![The two styles converged](docs/img/convergence.svg)

**2. Barcelona's press faded, and the scoreline does not explain it.** With the score level, PPDA went from 8.4
(2009-13) to 19.9 (2017-21), change +11.4 [+8.0, +15.9]. In 2017-21 Barcelona led for only 20% of the minutes,
so "they sat back while winning" is not the reason. Press success and balls stripped fell the same way. Real Madrid's
press, meanwhile, became more effective.

![Barcelona's press faded regardless of the score](docs/img/press.svg)

**3. Losing the ball in midfield is what hurts.** Barcelona's central-midfield losses (zone 5) end in an opponent shot
12.5% of the time, against 1–4% in the attacking third, although most of those shots come from distance. Only 1 of
Barcelona's 744 losses after a controlled touch led to a goal within 20 seconds; Real Madrid's led to 5.

![Where losing the ball costs a shot](docs/img/zones.svg)

### How sure are these numbers?

Each period average rests on only 6–8 matches, so every average in the dashboard carries a **90% bootstrap
interval**: the period's matches are resampled with replacement 5,000 times and the metric is recomputed from the
resampled totals. The match is the unit of resampling because events within a match are not independent. A change
between periods is called clear only when its interval excludes zero; 56 of the 108 period-to-period changes are.
Example of one that is not: Real Madrid's PPDA with the score level, 2005-09 → 2017-21, +0.4 [−2.7, +3.2].

**Read "clear" with two caveats.**

- *Many comparisons.* 108 period-to-period changes are each tested with a 90% interval, so even if nothing had
  changed, about 1 in 10 (around 11 of 108) would look clear by chance. 56 clear is far more than that, so the
  overall picture is not luck, but any single clear change could be one of the chance ones. The same holds for the
  league tables (138 of 252 changes and 86 of 182 contrasts clear). No correction for multiple comparisons is
  applied; the headline findings above are the ones that are large and consistent across related metrics.
- *Small samples.* With 6–8 matches per period, percentile bootstrap intervals tend to be too narrow: resampling
  a handful of matches cannot show variation those matches did not happen to contain. The true uncertainty is
  probably somewhat larger than the intervals suggest, so borderline "clear" results deserve the least trust.

---

## About this repository

This is the public showcase: the results and the live dashboard. The pipeline behind it (PostgreSQL event store,
dbt models, Dagster orchestration, 16 data quality checks, tests) is kept in a private repository.

**© 2026 arslannizzetali. All rights reserved.** The analysis, dashboard and text may be viewed and linked
to, but not copied, redistributed or reused without written permission. The underlying match data belongs to
StatsBomb and is used under its [open data terms](https://github.com/statsbomb/open-data).
