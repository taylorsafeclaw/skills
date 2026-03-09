# Rate Tables & Multipliers

## Developer Hourly Rates (USD, 2024-2025)

### By Region
| Region | Junior | Mid | Senior | Lead/Architect |
|--------|--------|-----|--------|----------------|
| US (General) | $50 | $65 | $80 | $100 |
| US (California/NYC) | $65 | $85 | $100 | $130 |
| Western Europe | $45 | $60 | $75 | $95 |
| Eastern Europe | $25 | $35 | $50 | $65 |
| South/SE Asia | $15 | $25 | $40 | $55 |
| Latin America | $20 | $30 | $45 | $60 |
| Global Blended | $35 | $50 | $65 | $85 |

### Default Rate Selection
- Solo dev / small startup → Mid rate
- Funded startup → Senior rate
- Enterprise → Lead/Architect rate
- Default if unspecified: **US Mid ($65/hr)**

## AI Productivity Multipliers

These multiply the estimated hours. Lower = faster (more AI leverage).

| AI Usage Level | Multiplier Range | Description | Source Basis |
|----------------|-----------------|-------------|-------------|
| None | 1.00 | Traditional development | Baseline |
| Light | 0.90–1.00 | Autocomplete, code suggestions | Google internal ~10% gain |
| Normal | 0.75–0.85 | Copilot-style + chat assistance | Peng et al. 2023, GitHub surveys |
| Heavy | 0.60–0.70 | AI-first greenfield, vibe coding | Optimistic bound, greenfield only |

### Important Constraints
- **Never claim >40% time reduction** — METR study (2025) showed AI made experienced devs 19% *slower* on familiar codebases
- Heavy multiplier only applies to greenfield projects with AI-friendly stacks (Python, JS/TS, Go)
- Legacy/exotic stacks get Normal at best regardless of claimed AI usage
- Default if unspecified: **Normal (0.80)**

## Overhead Multipliers

| Factor | Multiplier | Applies When |
|--------|-----------|--------------|
| Project management | 1.10–1.20 | Teams > 2 people |
| Testing & QA | 1.15–1.25 | Production-grade code |
| DevOps & infra | 1.05–1.15 | Has CI/CD, deployment configs |
| Documentation | 1.05–1.10 | Has docs/ folder or wiki |
| Combined default | **1.25** | Applied to all estimates |

## Base Hours per KLOC

| Complexity Score | Hours/KLOC | Description |
|-----------------|------------|-------------|
| 1–2 | 4–6 | Static sites, simple scripts |
| 3–4 | 7–12 | CRUD apps, simple APIs |
| 5–6 | 13–20 | Full-stack apps, moderate business logic |
| 7–8 | 21–35 | Complex systems, real-time features, auth |
| 9–10 | 36–60 | Distributed systems, compilers, ML pipelines |

## Bytes-to-LOC Conversion

Average bytes per line of code by language:

| Language | Bytes/Line |
|----------|-----------|
| Python | 45 |
| JavaScript | 35 |
| TypeScript | 38 |
| Go | 40 |
| Java | 45 |
| Kotlin | 40 |
| Ruby | 35 |
| Rust | 42 |
| C | 35 |
| C++ | 40 |
| C# | 42 |
| PHP | 38 |
| Swift | 40 |
| Dart | 38 |
| HTML | 50 |
| CSS/SCSS | 30 |
| Shell/Bash | 30 |
| SQL | 40 |
| Markdown | 60 |
| YAML/JSON/TOML | 25 |
| Default | 40 |

### LOC Counting Rules
- Only count **code languages** for valuation (exclude Markdown, YAML, JSON, TOML, config files)
- HTML/CSS count at 50% weight (lower complexity per line)
- Vendor/generated directories excluded: `node_modules`, `vendor`, `dist`, `build`, `.next`, `__pycache__`, `target`
