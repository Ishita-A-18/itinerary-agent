# Phase 2 trail: from batch-1 logs to fixes

All log files cited are in [evidence/batch1/](evidence/batch1/). Batch 1 ran the Phase 1 agent on the 22 inputs in `tests/inputs.jsonl`. Results ([CSV](evidence/batch1/batch_20261201-234227.csv)): **7 ok, 1 rule violation, 14 crashed.**

| Outcome | Runs | Cause |
|---|---|---|
| crashed | 6: Jaipur, Paris, Springfield, Tokyo, Rishikesh, Kyoto | Overpass `502 Bad Gateway`, no retry |
| crashed | 1: New York | Overpass `504 Gateway Timeout` after 54 s, no retry |
| crashed | 7: runs 16–22 (Reykjavik … Singapore) | Gemini `429`: free-tier daily quota used up |
| violations | 1: Leh | 3 places for 2 days, so day 2 was empty |
| ok | 7 | Delhi, Hampi, Hyderabad, Cherrapunji, Mumbai, Bangalor, London |

## The bug: one Overpass error crashes the whole run

**Symptom.** 7 of 22 runs ended `status=crashed` with no itinerary. In each one, the plan, geocode and weather steps had already succeeded. Paris ([run_20261201-234235-a7a1ca.jsonl](evidence/batch1/run_20261201-234235-a7a1ca.jsonl)):

```
#6 +3382ms  TOOL_CALL get_weather (131ms, ok)
#7 +3428ms  TOOL_CALL find_places (176ms, ERROR HTTPError: 502 Server Error: Bad Gateway)
#8 +3432ms  ERROR  ... agent.py line 106: places = f_places.result() ... tools.py: resp.raise_for_status()
#9 +3433ms  FINAL_OUTPUT status=crashed
```

**Hypothesis.** Overpass is a free shared server. Under load it refuses requests at once, without running the query. `find_places` makes a single attempt and raises, so a temporary refusal becomes a crash.

**Log lines that confirmed it.**
- The six 502s came back in 176–914 ms. A real query took 62–114 s in the successful runs, so these requests were refused before any work was done. That rules out a slow or bad query.
- The same endpoint succeeded 8 s after Paris failed: Delhi, [run_20261201-234243-0a6d5d.jsonl](evidence/batch1/run_20261201-234243-0a6d5d.jsonl), took 97 s and returned the full place list. So the server was intermittently overloaded, not down.
- The failures were spread across the batch (runs 1, 2, 6, 10, 12, 14), with successes in between. They didn't depend on the city or the categories.
- A manual retry outside the agent: Jaipur got a 502 on the first try and 43 places on the second (62 s).

**Hypothesis ruled out: our own concurrency.** Weather and places run in parallel, but only one Overpass request is ever in flight, and batch runs are sequential. The 502s are server load, not us exceeding the per-client limit.

**Fix** (`itinerary/agent.py`, `_find_places_with_retry`; `itinerary/tools.py`, `is_retryable`):
- Up to 4 attempts, rotating across 3 public Overpass endpoints with short waits. Each attempt has up to 150 s, and the whole loop has a 330 s budget. The timeout and budget were corrected in round 2 below.
- Retries happen only on 429, 502, 503, 504, timeouts and connection errors. A 400 (our query is wrong) fails at once.
- Each attempt is its own `tool_call` log line, plus a `decision` line saying why it retried.
- If every attempt fails, the run ends `status=failed` with each attempt's error, instead of a traceback.

**Fixes considered and rejected.**

| Option | Why not |
|---|---|
| Longer HTTP timeout | The 502s arrive in under 1 s, so a timeout never comes into play. |
| Retry the same endpoint only | During testing the main endpoint returned 502 for a 3-result query for minutes on end. A different server helps more than waiting. |
| Catch the error and return "failed" | Stops the crash, but the traveller still gets nothing. It's kept only as the last resort after all retries. |
| Run Overpass and weather one after the other | They are already independent; the failure is server-side. |

**Tests.** `tests/test_agent_offline.py`:
- a 502 is retried on the next endpoint, and both attempts appear in the log
- all attempts failing gives a clean `failed`
- a 400 is not retried

### Round 2: the fix's first live run exposed a regression in it

**Symptom.** A manual run, Istanbul, mosques and bazaars ([run_20261202-122657-18e36c.jsonl](evidence/manual/run_20261202-122657-18e36c.jsonl)), ended `failed` after **318 s**. The retry worked as designed: no crash, and every attempt was logged. But it still produced nothing:

```
+  3202ms find_places   1022ms ERROR 502 Bad Gateway        (overpass-api.de)
+106452ms find_places 101247ms ERROR ReadTimeout (100 s)    (maps.mail.ru)
+217161ms find_places 100705ms ERROR ReadTimeout (100 s)    (overpass-api.de)
+317902ms find_places 100737ms ERROR ReadTimeout (100 s)    (overpass.kumi.systems)
```

**Hypothesis.** The first version of the fix set the per-attempt timeout to 100 s, below Phase 1's 150 s. Three different servers all timing out at exactly 100 s points to our limit, not three outages.

**Log lines that confirmed it.** The successful `find_places` calls in batch 1 took 61, 65, 77, 77, 94, 96, 96 and **113 s** (Hampi). A 100 s limit would have cut off Hampi's success. Istanbul with 4 categories in a dense city is a heavier query than any of those.

**A second defect in the same code.** The "240 s overall limit" only stopped *starting* an attempt after 240 s. Attempt 4 started at 217 s and ran to 318 s.

**Fix.**
- Per-attempt timeout back to 150 s, above the slowest observed success.
- The budget is now a real deadline (330 s). Each attempt's timeout is capped at the time left, and no attempt starts with under 30 s left.
- The timeout is logged as part of each attempt's input.
- A test with a fake clock proves the loop stays inside the budget.

**Rejected.** Dropping the timeout entirely, which could hang a run indefinitely. Fewer attempts, which would lose the rotation that rescues 502s.

**After: the same input, re-run on the corrected code** ([run_20261202-123420-9ec92c.jsonl](evidence/manual/run_20261202-123420-9ec92c.jsonl)):

```
+  2467ms find_places    903ms ERROR 502 Bad Gateway        (overpass-api.de,  timeout=150)
+  6111ms find_places   1640ms ERROR 504 Gateway Time-out   (maps.mail.ru,     timeout=150)
+145990ms find_places 129876ms ok, 100 places               (overpass-api.de,  timeout=150)
          check passed=True   status=ok   total 147.6 s
```

Two servers refused, and the third attempt succeeded after **129.9 s**. Both versions of the fix were needed:
- Phase 1, with no retry, would have crashed on the first 502.
- The first fix, with its 100 s timeout, would have cut off the attempt that worked.

## Smaller issues from the same logs, also fixed

1. **Model quota retried in vain.** Runs 16–22 each spent about 36 s retrying a 429. The log cut the error at 300 chars. The full body says *"Generate content requests per day limit exceeded on Free Tier"*, limit **20**/day for `gemini-2.5-flash`, `retryDelay: 48116s`. The fix: a daily-quota 429 now raises at once (`QuotaExhausted`), and `run_batch.py` stops. Each run makes 2 model calls, so one batch of 22 needs 44.
2. **`show_log.py` crashed on Tokyo's log.** The Windows console (cp1252) can't print `東京都`. The scripts now write UTF-8.
3. **Logs cut the tool output.** The logger truncated fields at 6,000 chars. `find_places` output was cut in 5 of the 8 runs where it succeeded (Delhi, Hyderabad, Mumbai, Bangalore, London), so a reader couldn't verify that every itinerary stop was retrieved. The limit is now 500,000 chars.

## The feature: sparse-data mode, a guard the data needs

**Log evidence.** Leh, [run_20261201-235623-4c80d1.jsonl](evidence/batch1/run_20261201-235623-4c80d1.jsonl):
- `find_places` returned 3 places for a 2-day trip: 1 outdoor viewpoint and 2 monasteries.
- The forecast had day 2 at 63% (snow).
- The model put all 3 places on day 1. Its notes say *"it was not possible to create 3-5 stops for each day"*.
- The check failed: `2026-12-03: no stops`.

The model behaved correctly: it did not invent places. The single-plan design had no good answer for too little data.

**Feature.**
- Output now leads with **places to visit** (each with a visit time) and **time required** (total hours and days needed vs days asked), both computed in code from a per-category table.
- When there are fewer usable places than 3 per day, a single model call returns two options:
  - **A) Relaxed:** spread over all requested days.
  - **B) Ideal day(s):** every place, on as few days as possible.
- The checker verifies both options. The `plan mode` decision and its reason are logged.

**Rejected alternatives.**
- **Widen the search radius:** pulls in places from neighbouring towns, which the 15 km same-day rule would then split.
- **A second model call for the second option:** doubles quota use against a 20/day limit.

**Tests.** The Leh data itself (the real places and forecast from the log) gives two checked options. There are also tests that option B must use every place and that option A still obeys the rain rule.

## Model switch between phases

Batch 1 (Phase 1) ran on `gemini-2.5-flash`. Its free tier allows 20 requests a day, and each run makes 2, so it ran out at run 16. All Phase 2 runs use `gemini-3.5-flash-lite`, which has its own quota and is now Phase 2's default. Token counts are therefore **not** comparable across phases: Istanbul used 2.2k tokens, against 4–8k per successful batch-1 run, mostly because 2.5-flash spends output tokens on hidden reasoning. The before/after comparison rests on crashes, retries and rule checks, which don't depend on the model.

## Batch 2: the same 22 inputs on the Phase 2 agent

Logs and CSV: [evidence/batch2/](evidence/batch2/) ([CSV](evidence/batch2/batch_20261202-125705.csv)). Model `gemini-3.5-flash-lite`. No quota stop: all 22 runs reached the model.

| | Batch 1 (Phase 1) | Batch 2 (Phase 2) |
|---|---|---|
| ok | 7 | **14**¹ |
| rule violations (caught by the checker) | 1 | 4 |
| failed cleanly (reason given, no traceback) | 0 | 3 |
| crashed | 14 | **1** |

¹ One of the 14 is Cairo, which was planned for Cairo, Illinois (see new bug 2 below). It passed every check but answered the wrong question, so 13 of the 14 were right.

**The Overpass fix, live.** `find_places` hit a 502/504 on its first attempt in **11 of 22** runs. The retry rescued 9 of them (Jaipur, Hampi, Hyderabad, Mumbai, Cherrapunji, London, Rishikesh, Udaipur, Singapore). Mumbai and Singapore needed a third attempt. Under Phase 1, all 9 would have crashed. The other 2, Springfield and Kyoto, used all 4 attempts across 3 servers (502, 504, 502, then a 150 s timeout) and ended `failed` with each attempt listed. That is the designed last resort when every public server is down. The slowest successful query was 129.7 s (Shillong), under the 150 s per-attempt limit.

**Sparse mode, live.** It ran 4 times: Leh, Rishikesh, Goa and Cairo.
- **Leh**, the input that motivated the feature, now ends `ok`. Batch 1 had failed with `2026-12-03: no stops`. Both days were rainy, so the 4 outdoor places were set aside and the 2 monasteries were planned across the 2 days. Both options passed the check.
- **Rishikesh** and **Goa** ended `violations`. The checker caught same-day stops 15.4–24.3 km apart: Rajaji National Park's centre point lies ~19–24 km from the town stops. The feature behaved correctly here. With so few places, packing everything into one "ideal day" can break the distance rule, and the checker reports that instead of passing it.
- **Reykjavik** found only outdoor places with rain on both days. It ended `failed` with that reason, rather than planning outdoor stops in the rain.

### New bug 1: one Open-Meteo 503 crashed a run (fixed)

**Symptom.** Cherrapunji ([run_20261202-130702-563b3a.jsonl](evidence/batch2/run_20261202-130702-563b3a.jsonl)) is the only crash in batch 2:

```
find_places    799ms ERROR 502 Bad Gateway  -> retried
get_weather    845ms ERROR 503 Service Unavailable
find_places 109379ms ok                     (the retry worked, but was wasted)
ERROR  HTTPError 503 ... api.open-meteo.com     status=crashed
```

**Hypothesis.** This is the same class of bug as the Overpass one. The batch-1 trail listed it as an untested risk, because `get_weather` had never failed. A free shared server refused one request, and the call made a single attempt.

**Confirmed by the log.** The 503 came back in 845 ms, a refusal rather than a slow query. Every other weather call in both batches succeeded in under 1 s.

**Fix.** `_get_weather_with_retry` makes 3 attempts, waiting 0, 2 and 5 s, and retries only the same retryable errors as `find_places`. Each attempt and retry decision is logged. If all 3 fail, the run ends `failed` ("weather service unavailable…"), not `crashed`. The waits are short because a healthy Open-Meteo answers in under 1 s, unlike Overpass's 60–130 s. **Rejected:** rotating endpoints, because Open-Meteo has no public mirror, and skipping the weather to plan without it, because the rain rule is half of the outcome. **Tests:** a 503 followed by success gives `ok` with both attempts in the log; three 503s give a clean `failed`.

### New bug 2: an ambiguous city name gives a confident wrong answer (made visible)

**Symptom.** Cairo ([run_20261202-133232-24109c.jsonl](evidence/batch2/run_20261202-133232-24109c.jsonl)) ended **`ok`, check passed**, for **Cairo, Illinois**. The test input meant Cairo, Egypt. The log shows the choice:

```
decision location: chosen "Cairo, Alexander County, Illinois, 62914, United States"
                   why "highest-ranked Nominatim result", alternatives 4
geocode output[2]: "القاهرة, مصر"  class=place type=city   (Cairo, Egypt)
```

**Why the checker can't catch it.** The checker tests the plan against the place that was chosen. A plan for the wrong Cairo can satisfy every rule. This is the worst failure in the batch, because it looks like success.

**Fix.** When another *country* has a city, town or administrative area with the same name, the location decision in the log names it, and the output says: *"NOTE: other places have this name too: … add the country, e.g. --city "Cairo, Egypt""*. Hamlets are ignored, so Leh is not flagged for a hamlet in Switzerland. **Rejected:** picking the "biggest" match automatically. Nominatim gives no population, and its own ranking already put Illinois first, so a second guess would still be a silent guess. Asking the traveller costs one more run, and an ambiguous city name costs a wrong trip. **Tests** use the real Cairo and Leh geocode results from batch 2.

### Found, not fixed: the model mixes up OSM id prefixes

London and Udaipur ended `violations` with *"place_id … was not retrieved (invented?)"*. The logs show the model did not invent anything. It copied the right number with the wrong type: `way/4075108` (Lincoln's Inn) came back as `node/4075108`, and `node/4830850421` (Jagmandir Palace) came back as `way/4830850421`. The checker caught both, so no unverified stop reached the traveller as a pass. A likely fix is to give places short ids (`P1`, `P2`, …) in the prompt and map them back in code. That was not done here, so it can be measured separately.

## Limits of this evidence

- **One batch per phase, on a shared free infrastructure.** Overpass was down for 2 inputs in batch 2. Different runs of the same input can differ, so these are counts from one batch, not rates.
- **The model changed between phases** (above), so the drop in crashes comes from the retry code, while the itinerary-quality differences may partly come from the model.
- **The weather retry and the ambiguity note are tested offline** with batch-2 data, not yet in a live batch.
