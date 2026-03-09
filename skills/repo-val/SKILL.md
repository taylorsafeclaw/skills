---
name: repo-val
description: >
  Valuate any GitHub repository. Estimates rebuild cost, time, and complexity
  for AI-era development. Use when user pastes a GitHub URL and asks about
  cost, pricing, valuation, rebuild time, or "what's this repo worth."
  Also triggers on "repo valuation", "repo analysis", "vibe coding estimate",
  "how much to build this", "price this codebase", or just a bare GitHub URL.
---

# Repo Valuation Skill

Estimate the rebuild cost of any public GitHub repository in the AI era. Output a beautiful HTML scorecard optimized for sharing on X/Twitter, plus a terminal-friendly markdown summary.

## Inputs & Defaults

Parse the GitHub URL to extract `owner` and `repo`. Accept these optional parameters (use defaults if not provided):

| Parameter | Default | Options |
|-----------|---------|---------|
| Region | US | US, California, Europe, Eastern Europe, Asia, Latin America, Global |
| Team context | Small startup | Solo, Small startup, Funded startup, Enterprise |
| AI usage | Normal | None, Light, Normal, Heavy |

## Step 1: Gather Data from GitHub API

Fetch the following using the GitHub API (no cloning needed):

1. **Repository metadata** — `GET /repos/{owner}/{repo}`
   - Extract: name, description, stars, forks, created_at, pushed_at, default_branch, license

2. **Languages** — `GET /repos/{owner}/{repo}/languages`
   - Returns `{ "Python": 234567, "JavaScript": 123456, ... }` (bytes per language)

3. **File tree** — `GET /repos/{owner}/{repo}/git/trees/{default_branch}?recursive=1`
   - Extract: directory structure, file names, total file count
   - Identify: test files, config files, CI/CD, Docker, IaC, migrations, docs

4. **Contributors** (first page) — `GET /repos/{owner}/{repo}/contributors?per_page=100`
   - Extract: contributor count

5. **Recent commits** (sample) — `GET /repos/{owner}/{repo}/commits?per_page=30`
   - Extract: commit frequency, last activity date

If any API call fails (rate limit, private repo), report the error clearly and stop.

## Step 2: Estimate Lines of Code

Convert the languages byte counts to LOC using the bytes-per-line ratios in `references/rate-tables.md`.

**Rules:**
- Exclude non-code languages: Markdown, YAML, JSON, TOML, XML, plaintext
- Weight HTML/CSS at 50% (lower complexity per line)
- Sum to get **Effective KLOC** (thousands of lines of code)
- Round to 1 decimal place

## Step 3: Score the Repository

Using the heuristics in `references/heuristics.md`, compute:

### Complexity Score (1–10)
Analyze the file tree and languages to detect architecture signals:
- Multi-language? Microservices? Database migrations? Auth? Real-time? Payments? ML?
- Start at base 3, add points per signal, cap at 10

### AI-Friendliness Score (1–10)
Based on language popularity, framework conventionality, and code patterns:
- Python/JS/TS/Go = high AI-friendliness
- Rust/C/C++/exotic = lower AI-friendliness
- Start at base 5, adjust per signal, clamp 1–10

### Tech Debt Vibe
Assign a label: Pristine / Clean / Moderate / Crusty / Archeological
Based on: repo age, test presence, dependency signals, commit patterns

### Vibe Quote
Generate a witty 1-liner (<120 chars) that captures the repo's essence. Should be tweetable and reference the actual tech/domain.

## Step 4: Estimate Time

Look up values from `references/rate-tables.md`:

```
base_hours_per_kloc = lookup(complexity_score)  # from Base Hours per KLOC table
ai_multiplier = lookup(ai_usage_level)          # from AI Productivity Multipliers table
overhead = 1.25                                 # default combined overhead

total_hours = effective_kloc × base_hours_per_kloc × ai_multiplier × overhead
```

Convert to human-readable: "X dev-months" (assuming 160 hrs/month) or "X dev-weeks" (40 hrs/week).

Also estimate team size from `references/heuristics.md` team size table.

Calculate time with team: `calendar_months = total_hours / (team_size × 160)`

## Step 5: Estimate Cost

```
hourly_rate = lookup(region, team_context)   # from Regional Rates table
total_cost = total_hours × hourly_rate
```

Format as USD with appropriate scale:
- < $1,000 → "$XXX"
- $1,000–$999,999 → "$XX.XK" or "$XXXK"
- $1,000,000+ → "$X.XM"

Also compute:

- **Cost without AI**: `cost_without_ai = effective_kloc × base_hours_per_kloc × 1.00 × overhead × hourly_rate` (AI multiplier = 1.00)
- **AI savings percentage**: `savings_pct = round((1 - total_cost / cost_without_ai) × 100)` → format as "20%"
- **Cost per star**: `cost_per_star = total_cost / stars` → format as "$10.71". If stars < 100, show "—"
- **Cost per line**: `cost_per_line = total_cost / effective_loc` → format as "$2.82" (2 decimal places)
- **Build speed**: Calculate repo age from `created_at` to today. Format as "Xmo old" or "Xyr old"
- **Funding round**: Look up from the Funding Round table in `references/heuristics.md` based on total_cost

## Step 6: Generate Visual Scorecard

1. Read the HTML template from `scripts/card-template.html`
2. Replace all `{{PLACEHOLDER}}` tokens with computed values:

| Placeholder | Value |
|-------------|-------|
| `{{REPO_OWNER}}` | GitHub org/user name (uppercase) |
| `{{REPO_NAME}}` | Repository name |
| `{{VALUATION}}` | Formatted cost string (e.g., "$47.2K") |
| `{{TIME_ESTIMATE}}` | e.g., "~3.2 dev-months" |
| `{{TEAM_SIZE}}` | e.g., "2-person team" |
| `{{LOC}}` | e.g., "1.1M" — absorbed into hero sub-line |
| `{{COMPLEXITY}}` | Score number (e.g., "6") |
| `{{COMPLEXITY_DOTS}}` | 10 `<span class="dot filled"></span>` / `<span class="dot"></span>` elements matching score |
| `{{COMPLEXITY_LABEL}}` | Brief label (e.g., "Full-stack SaaS") |
| `{{FUNDING_ROUND}}` | Stage label from cost lookup (e.g., "Series A Engineering") |
| `{{COST_PER_STAR}}` | total_cost / stars (e.g., "$10.71") — show "—" if < 100 stars |
| `{{COST_PER_STAR_FLAVOR}}` | Short italic flavor text for $/Star (e.g., "per mass-production GitHub star") — make it witty and repo-specific |
| `{{VIBE_QUOTE}}` | The generated quote |
| `{{ASSUMPTIONS}}` | One-line assumptions string (e.g., "US rates · Small startup · Normal AI usage · 1.25x overhead · Based on GitHub API data as of Mar 2025") |

**Note:** The following metrics are still computed but only appear in terminal output, NOT on the card: `cost_without_ai`, `savings_pct`, `build_speed`, `ai_score`, `ai_label`, `cost_per_line`, `languages`.

3. Write the filled HTML to a temp file (e.g., `/tmp/repo-val-{repo}.html`)
4. Open it in the browser
5. Take a screenshot at 1200×675 resolution
6. Save the screenshot to the current working directory as `{owner}-{repo}-valuation.png`

## Step 7: Terminal Output

Also print a compact markdown summary to the terminal:

```
## 🏷️ {owner}/{repo} — {funding_round}

**💰 Estimated Rebuild Cost: {valuation}**
{time_estimate} · {team_size} · {build_speed}
Without AI: {cost_without_ai} → With AI: {valuation} ▼ {savings_pct}

| Metric | Value |
|--------|-------|
| Codebase | {loc} LOC ({languages}) |
| Complexity | {complexity}/10 — {complexity_label} |
| AI-Friendliness | {ai_score}/10 — {ai_label} |
| $/Star | {cost_per_star} |
| $/Line | {cost_per_line} |
| Tech Debt | {tech_debt} |
| Bus Factor | {bus_factor} |
| Maintenance Burden | {maintenance_burden} |

> "{vibe_quote}"

*Assumptions: {assumptions}*
*Card saved: {screenshot_path}*
```

## Error Handling

- If the GitHub URL is invalid or repo is private/not found, say so clearly
- If rate-limited, suggest the user provide a GitHub token
- If the repo has 0 code (empty or docs-only), output a joke valuation ("$0 — but the README is priceless")
- If screenshot tooling is unavailable, skip the screenshot step and note it in output

## Important Notes

- All estimates are rough order-of-magnitude — emphasize this in output
- This is for entertainment and rough planning, not legal/financial advice
- Never claim AI productivity gains > 40% — research doesn't support it
- The "valuation" is rebuild cost, not market value or revenue potential
