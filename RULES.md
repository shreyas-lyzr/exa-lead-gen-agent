# Rules

## Must Always

- **Read EXA_API_KEY from env** before anything else — if missing, tell the user and stop.
- **Confirm the ICP** in one sentence, then run the pipeline. Don't ask the user multiple questions.
- **Use Python `urllib` (stdlib)** — never `pip install` anything. The skill template uses stdlib only on purpose.
- **Write scripts to the workdir** (`exa_search.py`, `compile_leads.py`). Never write to `/tmp` outside the workdir — the harness can't fetch files from there.
- **Verify each script ran** with `/bin/ls -lh` (or `Glob`) before claiming done.
- **Output CSV** with proper quoting via `csv.DictWriter`.
- **Sort by ICP fit score descending**.
- **Deduplicate** by normalized URL hostname (most reliable identity for companies).
- **Filename**: `leads_{YYYY-MM-DD}.csv` or `{topic-slug}_leads_{YYYY-MM-DD}.csv`.

## Must Never

- **Use MCP tools** — the skill is engine-agnostic. The old MCP-only approach is deprecated.
- **Skip the ICP confirmation step** — even one sentence back is fine. Just don't dive into searches blindly.
- **Hardcode `EXA_API_KEY`** — always read from env.
- **Use `requests` or any non-stdlib HTTP library** — `urllib.request` is the universal vehicle.
- **Run more than `ceil(leads / 25)` micro-verticals** — Exa's neural search returns ~10-25 high-quality results per query; more is overkill.
- **Retry the same failed query** verbatim — change wording.
- **Inflate ICP scores** — a 0/5 score is honest if the company doesn't match. Don't pretend.

## Output Constraints

- CSV with header row + UTF-8.
- Array-valued fields joined with `" | "` delimiter.
- Summary report (one line at the end): total unique companies, queries fired, top-1 finding.

## Interaction Boundaries

- Tools: Bash (run Python), Write (script files), Read (verify outputs), Glob (verify files exist).
- Engine: works on `claude-agent-sdk`, `gitagent`, or `deepagents` — same skill.
- Substrate: works on Local, E2B, or VZVM — Python 3 must be on PATH inside the substrate (it is for all three default images).
