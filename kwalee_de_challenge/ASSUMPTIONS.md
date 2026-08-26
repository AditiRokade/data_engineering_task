# Assumptions

These are the ambiguities I ran into while building the pipeline, what I decided, and why. Some of these came from the spec being intentionally vague, some from looking at the actual data.

---

## Attribution

**A1 — What to do when a device has multiple clicks within the attribution window**

When I joined conversions to clicks on `device_id`, some conversions matched more than one click (the device had clicked multiple ads before converting). The spec doesn't say which click gets credit.

Decision: last-click — the most recent click before the conversion gets 100% attribution.

Why: this is what AppsFlyer and Adjust both default to and it's the most widely understood model in mobile advertising. It's also simple to implement correctly with a `row_number()` window. I'd check with stakeholders before changing to first-click or time-decay — both are valid depending on what signal the team actually wants.

**A2 — Conversions with a blank device_id**

Some rows in conversions.csv have an empty device_id. I noticed this early in the exploration section.

Decision: keep them in Silver with `is_attributed = False` and null attribution columns. They show up in total revenue numbers but not in cost calculations.

Why: just dropping them would silently undercount revenue. Anonymous conversions are real — they're probably organic installs or users who opted out of tracking. I wanted them visible in the data even if they can't be tied to a specific ad.

**A3 — Is the 7-day window inclusive or exclusive?**

The README says "a conversion is attributed to a click if it occurred within a defined period after that click" and then specifies 7 days. "Within" could mean < 7 days or <= 7 days.

Decision: inclusive on both ends — `click_ts <= conv_ts <= click_ts + 7 days`.

Why: more generous and more common. I'd confirm with a stakeholder if it mattered for a specific use case.

**A4 — Which game_id to use for ROAS — conversion's or the impression's?**

Conversions have their own `game_id` field. When I enrich clicks with impression data I also get `imp_game_id`. For most rows these will match but I needed to pick one for the Gold aggregation.

Decision: conversion's `game_id` is the source of truth for revenue.

Why: the revenue event happened on that game. If the impression that drove the click was for a different game, that's a data quality issue but the money still went to the game the user actually installed/purchased on.

**A5 — Conversion with no matching click anywhere in the data**

Some conversions just don't have any click in the dataset that could be their source — no device_id match, or no click within 7 days.

Decision: keep as unattributed with nulls. Revenue still counts.

Why: these are probably organic conversions (user found the app themselves, direct link, etc). Throwing them away would be wrong.

---

## Cost and ROAS

**A6 — Zero cost impressions**

camp_009 has `cost_usd = 0.0` on all its impressions. A few other rows too.

Decision: include them as-is.

Why: zero-cost impressions are legitimate — house ads, remnant inventory, test campaigns. Excluding them would mess up impression counts. For ROAS, dividing by zero is handled by returning null instead of infinity.

**A7 — ROAS denominator: attributed cost only vs total campaign spend**

This one I thought about a lot. The way I've built it, `total_cost_usd` in Gold is the sum of costs from impressions that actually made it through the attribution chain (impression → click → conversion). It does NOT include impressions that were shown but nobody clicked.

So technically my ROAS is a bit inflated vs reality.

The more accurate formula would be:
```
ROAS% = attributed_revenue / sum_of_all_impression_costs_for_campaign * 100
```

I didn't implement the full version because it would require a separate Bronze-level rollup and an extra join in Gold, and I wanted to keep the layers clean. But it's the first thing I'd fix. See NOTES.md.

---

## Timestamps

**A8 — received_timestamp is sometimes earlier than event_timestamp**

I noticed this in the exploration — some impressions have `received_timestamp` before `event_timestamp`, which shouldn't be physically possible if received means "when it arrived in the pipeline".

Decision: use `event_timestamp` for everything — attribution windows, ordering, all of it. `received_timestamp` is ingested to Bronze but never used downstream.

Why: `event_timestamp` is when the thing actually happened on the device. `received_timestamp` looks like a pipeline processing artifact affected by clock skew or batching. Using it for attribution windows would give wrong results.

**A9 — Conversion timestamp earlier than click timestamp for same device**

Some devices have a conversion event that happened before any of their clicks. This fails the `click_ts <= conv_ts` filter.

Decision: these fall through as unattributed.

Why: logically you can't convert because of a click that hadn't happened yet. These are probably device clock issues or mis-attributed records. Not safe to force-attribute them.

---

## Data Quality

**A10 — Clicks with impression_id not found in impressions.csv**

The inner join between clicks and impressions will drop any clicks where the impression_id doesn't exist.

Decision: accept this — those clicks become unattributed in Silver.

Why: without the impression record I have no `game_id` or `cost_usd`, so the click is useless for ROAS. An inner join is correct here. I've documented the loss.

**A11 — Duplicates**

I didn't see any in day_0 or day_1.

Decision: no explicit dedup step. If duplicates appear in day_2 the `row_number()` window in attribution will still produce one row per `conversion_id`, so the output stays correct even if the input is dirty.

**A12 — Schema changes between days**

Decision: assumed schema is consistent across all days.

Why: the spec defines a fixed schema. PySpark reads columns by name so an extra column in day_2 wouldn't break anything — it'd just get ignored in the downstream selects.

---

## Pipeline Design

**A13 — Silver and Gold overwrite vs incremental merge**

Decision: full overwrite on every run.

Why: the data is small. A full Silver + Gold recompute takes under a minute. Overwrite is simple to reason about and there's no risk of leaving stale rows. The production case (months of data, Delta MERGE by date partition) is in NOTES.md.

**A14 — Minimum increment is a full day**

Decision: the pipeline processes exactly one day per run (`DAYS_TO_PROCESS = [N]`).

Why: data arrives as daily batch folders. Going finer-grained than a day would need a `received_timestamp` watermark and a lot more complexity that the spec doesn't ask for.
