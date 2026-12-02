# Weather-aware itinerary agent

> **Phase 2 version.** Phase 1, the agent as first built, is the first commit (git tag `phase1`: `git checkout phase1` to run it). Its batch logs are kept in [evidence/batch1/](evidence/batch1/): 7 ok, 1 rule violation, 14 crashed. [PHASE2_TRAIL.md](PHASE2_TRAIL.md) records how those logs led to each change below: symptom, hypothesis, confirming log lines, fix and rejected alternatives.
> - **Bug fix:** `find_places` crashed 7 of 22 runs on Overpass 502/504 with no retry. It now retries up to 4 times across 3 servers (150 s per attempt, 330 s in total), logs every attempt, and ends a run as `failed` (not a crash) if all fail.
> - **From batch 2** ([evidence](evidence/batch2/), 14 ok (one of them Cairo, planned for the wrong city) / 4 violations / 3 failed / 1 crashed, against batch 1's 7 / 1 / 0 / 14):
>   - `get_weather` now retries, after one Open-Meteo 503 crashed Cherrapunji.
>   - When another country has a place with the same name, the output says so. Cairo was planned for Cairo, Illinois, and passed every check.
> - Gemini's free tier allows 20 requests/day for `gemini-2.5-flash`; a daily-quota 429 now fails at once and the batch stops, instead of retrying for 36 s per run.
> - Output is in plain English: a failed run says why and what to try next (e.g. "the places service was busy, try again in a few minutes") instead of printing the raw HTTP error, which stays in the log. A passed check lists the four rules that were verified in code.
> - Output is UTF-8, so non-Latin place names (Tokyo, Kyoto) no longer crash `main.py` / `show_log.py` on Windows.
> - **Model:** Phase 1 used `gemini-2.5-flash`. Its free tier allows 20 requests a day (2 per run), and that ran out at run 16 of batch 1. Phase 2 therefore defaults to `gemini-3.5-flash-lite` (set `GEMINI_MODEL` to change it). Token counts are not comparable across the two phases.
> - **Feature: sparse-data mode.** In batch 1, Leh found only 3 places for a 2-day trip and the plan left day 2 empty (`2026-12-03: no stops`). Output now starts with *places to visit* and *time required* (computed in code from a per-category visit-time table). When there are fewer usable places than 3 per day, the agent offers two options from one model call: **A) relaxed**, spread over all requested days, and **B) ideal day(s)**, with every place on as few days as possible. The code checks both against the outcome rules, and the log records why sparse mode was chosen.

**Outcome:** given a city, a number of days (1–3) and interests, produce a day-by-day itinerary in which every place is a real OpenStreetMap location retrieved for that city, outdoor stops fall only on days with under 40% rain chance, each day's stops are at most 15 km apart, and no place repeats. The check is done in code ([itinerary/checker.py](itinerary/checker.py)), not by the model.

## Run it in three commands

You need Python 3.10+ and a free Gemini API key from https://aistudio.google.com/apikey. On the first run, `main.py` asks for the key (hidden input) and saves it to `.env`, which git ignores. Nothing else to set up.

```bash
git clone https://github.com/Ishita-A-18/itinerary-agent.git && cd itinerary-agent
pip install -r requirements.txt
python main.py --city Jaipur --days 2 --interests history,food
```

## Other commands

| Command | What it does |
|---|---|
| `python run_batch.py` | Runs all 22 inputs in `tests/inputs.jsonl` and writes `results/batch_*.csv` |
| `python show_log.py --latest` | Prints the latest run's log step by step (`--full` adds prompts) |
| `python -m pytest` | Offline tests (no key, no network): checker rules, retries, sparse mode, logging, `.env` handling, plain-English output |

## How it works

```
input ─► plan (LLM: interests → categories)
      ─► geocode (Nominatim)
      ─► get_weather (Open-Meteo)  ┐ in parallel
         find_places (Overpass)    ┘
      ─► itinerary (LLM: assign retrieved places to days)
      ─► check (code: the outcome rules)
      ─► output + log
```

Each run writes `logs/run_<id>.jsonl` with these events: the input, the plan, every tool call (its input, output and duration), every model call (prompt, response and tokens), the decisions made, the check result, and the final output with total time and tokens.

## Data sources (all free)
- [Nominatim](https://nominatim.org/): geocoding, 1 request per second
- [Open-Meteo](https://open-meteo.com/): forecast, no key
- [Overpass API](https://overpass-api.de/): OpenStreetMap places
- [Gemini API](https://ai.google.dev/): model, free tier
