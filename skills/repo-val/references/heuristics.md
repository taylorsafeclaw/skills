# Scoring Heuristics

## Complexity Score (1–10)

Score the repo's implementation complexity based on these signals:

### Architecture Signals
| Signal | Points | Detection |
|--------|--------|-----------|
| Single language, flat structure | +0 | < 3 top-level dirs |
| Multi-language project | +1 | > 2 languages with > 5% share |
| Microservices / monorepo | +2 | Multiple `package.json`, `go.mod`, `Cargo.toml`, or service dirs |
| Database migrations present | +1 | `migrations/`, `db/migrate/`, Prisma schema, Alembic |
| Auth/security implementation | +1 | Auth-related files, JWT, OAuth, session management |
| Real-time features | +1 | WebSocket, SSE, pub/sub patterns |
| Payment/billing integration | +1 | Stripe, payment processors, billing logic |
| ML/AI pipeline | +2 | Model files, training scripts, inference endpoints |
| Compiler/interpreter/VM | +3 | Parser, AST, codegen, bytecode |
| Custom protocol/networking | +2 | Protocol buffers, custom wire formats |

### File Structure Signals
| Signal | Points | Detection |
|--------|--------|-----------|
| Has test suite | +0.5 | `test/`, `tests/`, `__tests__/`, `*_test.*`, `*.spec.*` |
| Has CI/CD config | +0.5 | `.github/workflows/`, `.circleci/`, `Jenkinsfile` |
| Has Docker/containers | +0.5 | `Dockerfile`, `docker-compose.yml` |
| Has IaC (Terraform, etc.) | +1 | `terraform/`, `.tf` files, CloudFormation |
| Large config surface | +0.5 | > 10 config files in root |

### Scoring Formula
1. Start at base 3
2. Add points from signals above
3. Cap at 10
4. Round to nearest integer

### Quick Calibration
- **1–2**: README, static site, simple script, config-only repo
- **3–4**: CLI tool, simple API, basic web app, library
- **5–6**: Full-stack app with auth, moderate SaaS, mobile app
- **7–8**: Complex SaaS, real-time systems, multi-service architecture
- **9–10**: Distributed systems, compilers, databases, OS-level software

---

## AI-Friendliness Score (1–10)

How easily could AI assist in rebuilding this codebase?

### Positive Signals (increase score)
| Signal | Points | Reason |
|--------|--------|--------|
| Python, JS/TS, Go | +2 | Best AI training data coverage |
| Uses popular frameworks (React, Django, Express, Rails) | +1 | Well-represented in training data |
| Standard CRUD patterns | +1 | Highly predictable code |
| Good test coverage | +1 | AI can verify its output |
| Clean, conventional file structure | +0.5 | AI navigates better |
| Type annotations present | +0.5 | AI generates more accurate code |

### Negative Signals (decrease score)
| Signal | Points | Reason |
|--------|--------|--------|
| Rust, C, C++, Assembly | -2 | Complex memory management, less training data |
| Exotic/niche languages (Haskell, Erlang, Elixir, OCaml) | -1 | Less training data |
| Heavy algorithmic content | -2 | AI struggles with novel algorithms |
| Domain-specific logic (finance, medical, legal) | -1 | Requires domain expertise |
| Custom protocols or wire formats | -1 | Unique, non-standard patterns |
| Extensive use of macros/metaprogramming | -1 | Hard for AI to reason about |
| Tight hardware integration | -2 | Embedded, drivers, kernel code |

### Scoring Formula
1. Start at base 5
2. Add/subtract points from signals
3. Clamp to 1–10
4. Round to nearest integer

### Quick Calibration
- **8–10**: React CRUD app, Python API, standard web SaaS
- **5–7**: Full-stack with some custom logic, mobile apps, Go services
- **3–4**: Systems code, complex algorithms, exotic languages
- **1–2**: Kernel modules, hardware drivers, custom VMs

---

## Tech Debt Vibe (Qualitative Label)

Assign one of these labels based on repo signals:

| Label | Criteria |
|-------|----------|
| **Pristine** | < 1 year old, consistent style, types, tests, CI, clean git history |
| **Clean** | Well-maintained, some tech debt, mostly consistent patterns |
| **Moderate** | Mixed patterns, some legacy code, partial test coverage |
| **Crusty** | Old dependencies, inconsistent patterns, minimal tests |
| **Archeological** | Ancient deps, no tests, mixed paradigms, clearly legacy |

### Detection Signals
- **Age**: Check earliest commit date or creation date
- **Dependency freshness**: Latest release vs. used version of key deps
- **Test presence**: Ratio of test files to source files
- **Consistency**: Do files follow similar patterns?
- **README quality**: Maintained? Badges? Outdated instructions?

---

## Vibe Quote

Generate a short, witty 1-liner that captures the repo's essence. Guidelines:

- Should feel like a VC pitch meets developer humor
- Reference the actual tech stack or domain
- Keep under 120 characters
- Should be quotable / tweetable

### Examples by Archetype
| Archetype | Example Quote |
|-----------|--------------|
| Tiny utility | "A mass production factory disguised as a single function" |
| CRUD SaaS | "Another day, another CRUD — but this one's got vibe" |
| Complex system | "This repo has seen things you wouldn't believe" |
| ML/AI project | "Teaching machines to think, one gradient at a time" |
| CLI tool | "The terminal is the UI, and it slaps" |
| Legacy monolith | "A cathedral of code, built over many seasons" |
| Greenfield | "Fresh paint, new car smell, zero regrets (so far)" |

---

## Funding Round Label

Map the total rebuild cost to a funding-stage label for the scorecard badge:

| Rebuild Cost | Label |
|-------------|-------|
| < $50K | Side Project |
| $50K – $250K | Pre-Seed Engineering |
| $250K – $1M | Seed Engineering |
| $1M – $5M | Series A Engineering |
| $5M – $20M | Series B Engineering |
| $20M – $75M | Series C Engineering |
| $75M+ | Growth Stage Engineering |

Use the label that matches the `total_cost` range. Append "Engineering" to convey that this represents engineering effort, not actual funding.

---

## Team Size Estimation

Estimate equivalent team size from repo signals:

| Signal | Estimated Team |
|--------|---------------|
| 1 contributor, < 5 KLOC | Solo dev |
| 2–5 contributors, < 30 KLOC | Small team (2–4) |
| 5–15 contributors, 30–100 KLOC | Medium team (4–8) |
| 15+ contributors, 100K+ LOC | Large team (8+) |

Use contributor count from GitHub API as primary signal, LOC as secondary.
