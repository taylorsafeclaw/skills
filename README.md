# repo-val

Valuate any GitHub repository. Estimates rebuild cost, time, and complexity for AI-era development.

## Install

```bash
npx skills add taylorsafeclaw/skills
```

## What it does

Paste any public GitHub repo URL and get:

- **Rebuild cost estimate** — what it would cost to rebuild from scratch today
- **Time & team estimate** — dev-months and recommended team size
- **Complexity score** — 1-10 based on architecture signals
- **AI-friendliness score** — how much AI can accelerate the rebuild
- **Visual scorecard** — 1200x675 HTML card optimized for sharing on X/Twitter

## Usage

Just paste a GitHub URL or say things like:

- "What's this repo worth? github.com/vercel/next.js"
- "How much would it cost to rebuild this?"
- "Repo valuation for facebook/react"

### Optional parameters

| Parameter | Default | Options |
|-----------|---------|---------|
| Region | US | US, California, Europe, Eastern Europe, Asia, Latin America, Global |
| Team context | Small startup | Solo, Small startup, Funded startup, Enterprise |
| AI usage | Normal | None, Light, Normal, Heavy |

## How it works

1. Fetches repo data via GitHub API (no cloning)
2. Estimates lines of code from language byte counts
3. Scores complexity and AI-friendliness from file tree signals
4. Applies regional rates, AI multipliers, and overhead
5. Generates a visual scorecard + terminal summary

## License

MIT
