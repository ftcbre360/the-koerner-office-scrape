# The Koerner Office Scrape — Adaptation Prompt

A reusable prompt + changelog describing the **minor changes** needed to adapt the
base scraper to **The Koerner Office** podcast for a **build (Tim Ferriss "muse") thesis**.

**Base tool:** [`ftcbre360/acquiring-minds-scrape`](https://github.com/ftcbre360/acquiring-minds-scrape)
— a zero-dependency, config-driven podcast-RSS scraper.

> TL;DR: the code is the *same, host-agnostic* `scrape.py`. Scanning a second,
> differently-hosted podcast with a different thesis required **one new config
> file + ~8 lines of generic cleanup** — no rewrite.

---

## Prompt

> Adapt the `acquiring-minds-scrape` tool to scan **The Koerner Office** podcast
> for build-thesis fits. Make only these minimal changes; leave fetch, parse,
> guest heuristic, include/exclude filter, dedupe, export, and `--match`
> untouched.

### 1. Point it at the Buzzsprout feed (no code change)

The Koerner Office is hosted on **Buzzsprout**, not Transistor. The parser reads
standard RSS, so this is just a URL:

```
feed_url = https://feeds.buzzsprout.com/2241079.rss
# run:
python3 scrape.py --config thesis_config_build.json
```

### 2. Add a BUILD thesis config: `thesis_config_build.json`

Distinct from the acquisition config. Muse criteria: **asset-light, recurring,
remote, low starting capital, ideally B2B mission-critical.** AI-resistance is
**not** a hard gate (building downside is capped at $0, not leveraged debt) and
local-service-with-labor is **allowed** (not ideal).

- `include_keywords`: productized, subscription, recurring, SaaS, micro-saas,
  newsletter, membership, retainer, no-code, marketplace, directory, job board,
  bootstrap, B2B, workflow, bookkeeping, payroll, compliance, …
- `exclude_keywords`: **softened** — dropship, e-commerce, reselling, flipping,
  vending, real estate, short-term rental (local-labor is NOT excluded here).
- `moat_signal_keywords` + `ai_risk_keywords`: power the AI-durability screen (#4).

### 3. `declutter()` — strip Buzzsprout host-promo intro (~8 lines, generic)

Buzzsprout shows prepend a promo block: `"Check out my newsletter at <url> …
join my community at <url> ━ <real content>"`. Strip a leading promo segment
terminated by a heavy separator, guarded so it only fires on actual promos:

```python
text = raw
# Strip a leading promo segment terminated by a heavy separator. Some hosts
# (e.g. Buzzsprout) prepend "Check out my newsletter at <url> ... ━ <content>".
# Only strip when the pre-separator chunk looks promotional (URL or promo word).
m = re.match(r"^(.{0,500}?)(?:━|─|\|\|\|)\s*(.*)$", text, re.S)
if m and (
    "http" in m.group(1).lower()
    or re.search(r"newsletter|communit|check ?out|sponsor|subscribe|join my", m.group(1), re.I)
):
    text = m.group(2)
text = re.sub(r"https?://\S+", " ", text)  # drop URLs
```

This is written generically (any `━ / ─ / |||` separator) so it's not
Koerner-specific — it simply wasn't *needed* until a host that prepends promos.

### 4. Add the AI-durability screen — `moat_signal` / `ai_risk` columns

For a build thesis the right test is **"can AI commoditize the *moat*?"** —
not "can AI replicate the feature?" (it usually can). In `filter_candidates()`,
tag each candidate when the config supplies the keyword lists:

```python
c["moat_signal"] = bool(moat and moat.search(blob))   # subscription/brand/distribution/data/workflow
c["ai_risk"]     = bool(ai_risk and ai_risk.search(blob))  # wrapper/generic tool/commodity content
```

Add `moat_signal` and `ai_risk` to the candidate output columns. Heuristic:
`moat_signal=1 + ai_risk=0` is a first-pass durability signal — a *prompt for
judgment, not a verdict* (e.g., DesignJoy flags `ai_risk=1` because its
deliverable is AI-exposed, yet it's durable via brand/taste/subscription).

These columns are inert unless a config supplies the keyword lists, so they do
**not** affect Acquiring Minds runs.

---

## What did NOT change

`fetch_feed`, `parse_items`, the guest-name heuristic, include/exclude filtering,
`load_prior`/dedupe, CSV/JSON/Markdown export, and the `--match clean|raw` modes
are **byte-for-byte identical** to the base tool (one ~327-line `scrape.py`).

## Caveats specific to this show

- **No per-episode YouTube video IDs in the feed** — only the channel link and
  occasional guest-channel links. Use YouTube *search* links per episode.
- **Coarse keyword precision** — Koerner is an ideas/clickbait show (every
  episode is "a business idea"), so the keyword pass over-collects (~268/400);
  human tiering carries the weight. (On case-study shows like Acquiring Minds the
  same code is high-precision, ~32 hits.)
- **Two eras** — early "Startup Gems" / "Koerner's Corner" (the `0XX:` titles,
  largely audio-first, pre-rebrand) vs recent "The Koerner Office" (`Ep. #NNN`).
  Episode numbers collide across eras — disambiguate by era when listing.
- **Screen descriptions, not titles** — clickbait titles hide the real model;
  filter on the cleaned description to avoid false negatives.
