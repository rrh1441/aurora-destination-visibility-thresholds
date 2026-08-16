# Aurora Destination Visibility Thresholds — 69 Locations, Geomagnetic Latitude & Minimum Kp Index (2026)

Geomagnetic latitude and minimum planetary Kp index needed to see aurora from 69 named viewing destinations worldwide, plus a per-month (Jan-Dec) 0-3 visibility score reflecting dark-hour availability and typical seasonal cloud/daylight conditions. A live space-weather Kp forecast only tells you how active the aurora is globally — this is the lookup table that turns that number into "can I see it from this specific place, and in which months." 69 of 69 rows carry a geomagnetic latitude.

Data: [`seeauroratonight-destination-visibility-thresholds.csv`](./seeauroratonight-destination-visibility-thresholds.csv) — one row per destination, 69 rows.

## Why this exists

Space-weather sites publish a single global Kp index (0-9) for "how active the aurora is right now."
That number alone does not tell you whether a specific city or park will actually see anything — that
depends on the location's geomagnetic latitude (how close it sits under the auroral oval) and the
season (dark-hour availability, typical cloud cover). This dataset is the per-destination lookup table
that combines both.

## Columns

| column | meaning |
| --- | --- |
| `lat` / `lon` | geographic coordinates. |
| `geomagnetic_lat` | magnetic latitude — the distance from the geomagnetic pole that actually determines auroral-oval proximity (differs from geographic latitude, sometimes substantially). |
| `min_kp_index` | the minimum planetary Kp index (0-9 NOAA scale) typically required to see aurora from this location on a clear night. |
| `visibility_jan`...`visibility_dec` | a 0-3 relative visibility score per month, reflecting dark-hour availability and typical seasonal conditions (0 = not viewable that month, e.g. midnight sun; 3 = peak season). |
| `best_months` | the ranked best months to visit for aurora viewing. |
| `season` | the practical viewing-season window in plain language. |

**Sourcing caveat, stated plainly.** `min_kp_index` and monthly visibility scores are compiled from
published aurora-tourism and geomagnetic-latitude references per destination, not from a single
authoritative feed — treat as a planning guide, not a guarantee; actual visibility on any given night
also depends on real-time cloud cover and moon phase.

## Source and license

Compiled and maintained by **[See Aurora Tonight](https://seeauroratonight.com)** (seeauroratonight.com) — scores live Kp forecasts against
these per-destination thresholds for a real-time "see it tonight" verdict. Licensed CC-BY-4.0.
