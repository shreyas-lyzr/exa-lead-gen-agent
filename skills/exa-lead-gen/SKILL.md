---
name: exa-lead-gen
description: "Generate enriched lead lists using Exa search. Engine-agnostic — calls Exa's REST API directly from a Python script using stdlib only (no pip, no MCP). Triggers on leads, lead gen, prospect list, find companies, ICP, outbound list."
allowed-tools: "Bash, Read, Write, Agent"
---

# Lead Generation via Exa REST API

Generate enriched lead lists by calling Exa's `/search` REST API from a Python script. **No MCP server required, no pip install required** — uses Python's stdlib `urllib.request`. This means the skill works against ANY engine that has Bash + Write tools (claude-agent-sdk, gitagent, deepagents).

## Prerequisites

Just `EXA_API_KEY` in the environment. Get one at https://dashboard.exa.ai/api-keys. If `EXA_API_KEY` isn't set:

```bash
echo "${EXA_API_KEY:+set}${EXA_API_KEY:-MISSING}"
```

If `MISSING`, tell the user to pass `envs: { EXA_API_KEY: '...' }` on their ComputerAgent and stop.

## Workflow (5 steps)

### 1. Confirm the ICP with the user

State back what you understand in ONE short sentence:
> "ICP: Series A-C SaaS, 50-500 employees, US, using LangChain. Target: VP Engineering. Need: 15 leads."

Then run the pipeline without asking again. If the user gave you a one-line ICP, skip the confirmation and just go.

### 2. Generate micro-verticals (no API call)

Decide how many to use:
- ≤20 leads → 2 micro-verticals
- 20-100 → ceil(count / 25) micro-verticals
- 100+ → ceil(count / 35) micro-verticals (overshoot for dedup)

Examples for "B2B SaaS using LangChain":
- "Series A B2B SaaS startups using LangChain for AI agents in production"
- "Series B/C SaaS companies with autonomous agent platforms built on LangChain"
- "B2B SaaS US-based companies hiring AI engineers who mention LangChain"

State the micro-verticals out loud (1-2 sentences) before launching the pipeline.

### 3. Write the Python search script

Use the Write tool to create `exa_search.py`:

```python
"""Hit Exa /search via urllib (stdlib). No pip install required."""
import json
import os
import sys
import urllib.request
from datetime import datetime, timezone

EXA_API_KEY = os.environ.get("EXA_API_KEY")
if not EXA_API_KEY:
    print("ERROR: EXA_API_KEY not set", file=sys.stderr)
    sys.exit(1)

QUERIES = [
    # ── REPLACE with your micro-verticals ──────────────────────────
    "Series A B2B SaaS startups using LangChain for AI agents in production",
    "Series B SaaS companies with autonomous agent platforms on LangChain",
]
NUM_RESULTS_PER_QUERY = 10   # 25 max per Exa call; tune for cost
OUTPUT_FILE = "exa_results.json"

def search(query: str, n: int) -> dict:
    body = {
        "query": query,
        "type": "neural",                # "neural" or "keyword" or "auto"
        "numResults": n,
        "useAutoprompt": True,            # Exa rewrites the query for relevance
        "contents": {
            "text": {"maxCharacters": 1500},     # snippet from the page
            "highlights": {"numSentences": 3},   # most relevant sentences
        },
    }
    req = urllib.request.Request(
        "https://api.exa.ai/search",
        method="POST",
        headers={
            "x-api-key": EXA_API_KEY,
            "content-type": "application/json",
        },
        data=json.dumps(body).encode("utf-8"),
    )
    with urllib.request.urlopen(req, timeout=60) as r:
        return json.loads(r.read().decode("utf-8"))

all_results = []
for q in QUERIES:
    print(f"  query: {q[:60]}...")
    data = search(q, NUM_RESULTS_PER_QUERY)
    for hit in data.get("results", []):
        all_results.append({
            "query": q,
            "title": hit.get("title", ""),
            "url": hit.get("url", ""),
            "published_date": hit.get("publishedDate", ""),
            "author": hit.get("author", ""),
            "text": (hit.get("text") or "")[:1500],
            "highlights": hit.get("highlights", []),
        })
    print(f"    → {len(data.get('results', []))} results")

with open(OUTPUT_FILE, "w") as f:
    json.dump({
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "total_results": len(all_results),
        "queries": QUERIES,
        "results": all_results,
    }, f, indent=2)
print(f"\nWrote {OUTPUT_FILE} with {len(all_results)} results")
```

### 4. Run it

```bash
python3 exa_search.py
```

If `python3` isn't on PATH, fall back to `/usr/bin/python3` or `python`. The script writes `exa_results.json` to the workdir. Verify with `/bin/ls -lh exa_results.json`.

### 5. Compile leads into CSV

Read the JSON, deduplicate companies (by normalized URL hostname), extract structured fields, score ICP fit. Use a second Python script:

```python
"""Compile leads CSV from exa_results.json."""
import csv
import json
import re
from urllib.parse import urlparse

with open("exa_results.json") as f:
    data = json.load(f)

# Dedupe by domain
by_domain = {}
for r in data["results"]:
    try:
        host = urlparse(r["url"]).netloc.lower().lstrip("www.")
    except Exception:
        continue
    if not host:
        continue
    # Keep the longest text snippet per domain (best signal)
    existing = by_domain.get(host)
    if existing is None or len(r.get("text", "")) > len(existing.get("text", "")):
        by_domain[host] = r

def extract_company_name(host: str, title: str) -> str:
    # Use the second-level domain as the canonical name, title case.
    name = host.split(".")[0]
    return name.title()

def score(text: str, icp_keywords: list[str]) -> int:
    text_lower = (text or "").lower()
    return sum(1 for kw in icp_keywords if kw.lower() in text_lower)

# ── REPLACE with the ICP keywords for your run ──────────────────
ICP_KEYWORDS = ["langchain", "ai agent", "series a", "series b", "saas"]

leads = []
for host, r in by_domain.items():
    leads.append({
        "company": extract_company_name(host, r.get("title", "")),
        "url": r.get("url", ""),
        "domain": host,
        "title_snippet": r.get("title", "")[:120],
        "icp_fit_score": score(r.get("text", ""), ICP_KEYWORDS),
        "reasoning": (r.get("text", "") or "")[:300].replace("\n", " "),
        "published_date": r.get("published_date", ""),
        "query": r.get("query", ""),
    })

leads.sort(key=lambda x: x["icp_fit_score"], reverse=True)

with open("leads.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=list(leads[0].keys()))
    w.writeheader()
    for row in leads:
        w.writerow(row)

print(f"Wrote leads.csv: {len(leads)} unique companies (deduped by domain)")
print("Top 5 by ICP fit:")
for L in leads[:5]:
    print(f"  {L['icp_fit_score']:>2} | {L['company']:<25} | {L['url']}")
```

Run it:
```bash
python3 compile_leads.py
/bin/ls -lh leads.csv
```

### 6. Report

One line:
```
Generated leads.csv — N unique companies (from M Exa results, K micro-verticals).
Top finding: <CompanyName> (score=X) → <URL>
```

Then stop.

## Common pitfalls

- **`urlopen` timing out**: Exa neural search can take 5-30s per query. Set `timeout=60` (the script already does).
- **`HTTPError: 401`**: EXA_API_KEY missing or wrong. Check `echo $EXA_API_KEY | head -c 8` — should start with a UUID-like prefix.
- **`HTTPError: 429`**: Hit rate limit. Wait 30s and retry, OR reduce `NUM_RESULTS_PER_QUERY`.
- **Empty `results` array**: Query too narrow. Use `useAutoprompt: True` (the script does this — Exa rewrites the query).
- **Garbage company names**: The dedup script uses `host.split(".")[0]` which works for most cases but fails for `s3-bucket.amazonaws.com` style domains. For high-quality lists, post-process with another LLM call to clean names.

## Engine compatibility

This skill is **engine-agnostic**:

| Engine | Status |
|---|---|
| `claude-agent-sdk` | ✓ Bash + Write available; runs verbatim |
| `gitagent` | ✓ Same — gitclaw's `cli` tool runs Python |
| `deepagents` | ✓ Same — deepagents has filesystem + bash via LangChain tools |

Same skill, three engines. The Python+stdlib approach is the universal vehicle.

## Exa API reference (quick)

- Docs: https://docs.exa.ai/reference/search
- Endpoint: `POST https://api.exa.ai/search`
- Auth header: `x-api-key: <key>`
- Key body fields:
  - `query` (string, required)
  - `type`: `"neural"` (default — semantic) | `"keyword"` (full-text) | `"auto"` (Exa picks)
  - `numResults` (1-25)
  - `useAutoprompt` (bool — let Exa rewrite the query for relevance)
  - `contents`: `{ text: { maxCharacters }, highlights: { numSentences } }`
  - `category`: `"company" | "research_paper" | "news" | "tweet" | ...` (constrain by content type)
  - `startPublishedDate` / `endPublishedDate` (ISO date strings — for recency filters)
  - `includeDomains` / `excludeDomains` (arrays of strings)

For deep extraction (full article contents, structured data), use `POST /contents` separately on the URLs returned by `/search`.
