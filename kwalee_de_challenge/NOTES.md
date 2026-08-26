# Notes

Random thoughts, things I noticed, things I'd do differently with more time, and questions I'd want to ask before putting this in production.

---

## The ROAS denominator problem

This is probably the most significant limitation in what I've built.

Right now `total_cost_usd` in the Gold layer is the sum of `cost_usd` from impressions that appear in the Silver attribution chain — so only impressions whose clicks led to an attributed conversion. That's not the same as total campaign spend.

If campaign X served 10,000 impressions but only 50 of them resulted in clicks that converted, my ROAS is only counting the cost of those 50 impressions. The other 9,950 are completely ignored. So ROAS looks way better than it actually is.

The correct version:
```
ROAS% = total_attributed_revenue / total_impressions_cost_for_campaign * 100
```

To fix it I'd add a separate Bronze aggregation — group impressions by campaign_id and sum cost_usd — then join that to the Gold campaign revenue table. It's not hard, I just didn't want to pollute the Gold layer with a join that felt like it belonged in Silver. If I had another hour this is what I'd fix first.

---

## Silver full overwrite will eventually hurt

At day_0 + day_1 scale it's fine, runs in seconds. But if this pipeline runs daily for a year you'd have 365 days of Bronze and recomputing the full Silver attribution join every day would get slow.

The production pattern I'd use:
- Write Silver partitioned by `conversion_event_ts` date
- Only recompute Silver partitions for new days
- Use Delta Lake `MERGE INTO` to handle late-arriving data (a click from day_3 could retroactively attribute a conversion from day_2 if it arrives late)

I've used a similar pattern at work for our Telecom Data Platform on AWS — we do incremental Glue jobs that only process new S3 partitions and use DynamoDB to track what's been processed.

---

## No data quality layer

There's no formal DQ step between Bronze and Silver. In a production pipeline I'd add checks at ingestion — probably AWS Deequ since that's what I've used in my current role (it runs natively on Spark and integrates with Glue).

Things I'd check:
- `impression_id`, `click_id`, `conversion_id` should never be null (if they are, the row is useless)
- `cost_usd` should be >= 0
- `revenue_usd` should be >= 0
- Every `click.impression_id` should exist in the impressions table — if it doesn't, something upstream broke
- `event_timestamp` shouldn't be in the future

Right now if any of these are violated the pipeline just silently absorbs the bad data. That's fine for a test but not for production.

---

## Questions I'd ask before shipping this

**Attribution model** — I went with last-click because it's the default everywhere, but it's not always right. For subscription revenue especially, you might want time-decay (later touches get more credit) or even multi-touch. I'd want the business/analytics team to sign off on last-click before it drives any real decisions.

**ROAS denominator** — covered above but this really needs a stakeholder decision. "Attributed spend" vs "total campaign spend" gives completely different ROAS numbers and someone on the business side needs to own that definition.

**camp_009 zero-cost impressions** — is this intentional? House ads? A misconfigured campaign? Worth a quick check before presenting any ROAS numbers that include it (currently ROAS is null for camp_009 which is correct but maybe surprising).

**Unattributed conversions in game ROAS** — right now they're included (revenue counted, cost is null). So if game_004 has a bunch of organic installs they show up in total_revenue_usd but not total_cost_usd. The ROAS calculation handles this gracefully but it could look misleading. Should these rows be excluded from game ROAS or kept? I'd want an explicit decision.

**day_2 schema** — any new columns? New campaigns? Anything structurally different? Just want to know if there are surprises before I'm live on a call.

---

## Things I'd build with more time

**Delta Lake** — swap all Parquet writes for Delta. I'd get ACID transactions, proper MERGE INTO for incremental Silver, and time-travel so I could query "what did Gold look like two days ago" without re-running anything. In my current project on AWS EMR we use Delta on S3 and it's made incremental pipelines much cleaner.

**Proper orchestration** — for a daily pipeline I'd set up EventBridge Scheduler → Step Functions → Glue jobs (one state for Bronze, one for Silver, one for Gold). CloudWatch alarms on job failure, SNS notifications to the team. That's basically what we do for the Telecom Data Platform at work.

**Parameterise the attribution window** — 7 days is hardcoded in the notebook right now. Should be a config value, especially if different games or campaigns end up needing different windows.

**Tests** — at minimum I'd want:
- A test that a conversion exactly 7 days after a click gets attributed, and 7 days + 1 second doesn't
- A test that when two clicks qualify, the most recent wins
- A test that null device_id conversions stay in Silver as unattributed (not silently dropped)
- An idempotency test: run Bronze ingestion for day_0 twice, verify total row count didn't double

**More Gold tables** — a few that would be immediately useful:
- Daily ROAS trend per campaign (so you can see if a campaign is improving over time, not just its all-time number)
- Funnel table: impressions → click rate → conversion rate per campaign (useful for diagnosing whether a bad ROAS is a click problem or a conversion problem)

---

## Data things I noticed

`camp_009` — all impressions in day_0 have `cost_usd = 0`. I haven't excluded it but it would be worth confirming what this campaign actually is.

`received_timestamp < event_timestamp` — this caught me off guard initially. A fair number of impression rows have a received timestamp that's hours before the event timestamp. My best guess is the received timestamp is set by a backend processing system using server time, while event_timestamp comes from the device and the two clocks aren't synced. Either way, using received_timestamp for anything would produce wrong results, so I ignored it.

`game_id` on conversions — I initially thought I'd have to derive game_id from the impression → click chain for all conversions. But conversions have their own `game_id` column which makes life much easier, especially for unattributed conversions where the chain is broken. I used this as the source of truth for game-level ROAS.
