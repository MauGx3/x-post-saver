# Project workflow guide

Scope: this repository. Purpose: find current project authorities. This map grants no
execution, commit or publication permissions.

Product: a fast, lightweight native Android app (Kotlin, Jetpack Compose) that takes a
public X post URL (typically from the share sheet) and exports its text, images and
videos as files. On-device, no backend, no X account required.

## Source map

| Concern | Read when | Source |
|---|---|---|
| Agent instructions | Every task | [CLAUDE.md](../CLAUDE.md) |
| Scraping strategy and evidence | Touching fetching, media selection, resilience | [ADR 0001](adr/0001-scraping-strategy.md) |
| Architecture | Planning, interfaces, module boundaries | Gap: no code yet. Planned modules are listed below; confirm when code exists |
| Engineering standards | Changed behavior | Gap: none written; see Adoption record |
| Verification | Any change | Gap: no build config yet (see Environment) |
| Requirements / tracker | Planning, PR work | Gap: none chosen; use `docs/` notes or the user's request until decided |
| Commit / branch / PR | Publishing | Gap: none chosen. Branch is `main`; no remote |
| Environment | Building or running | Below |
| Decisions and vocabulary | Significant tradeoffs | `docs/adr/`; glossary not needed yet |

Planned modules (Proposed, not built): `resolver` (layer chain from ADR 0001),
`model` (post, media), `export` (file writing), `app` (Compose UI, share target).

## Environment (observed 2026-12-18)

- No JDK, Android SDK, Gradle or adb on the author's Mac. The app cannot be built or
  run locally until installed; installing is a separate decision.
- Parent folder `Documents` is itself a git repo with no commits. This project must be
  its own repo; its `.git` was NOT yet initialized by setup (sandbox denied it).
- Live endpoint checks need network access; keep them few and polite (see ADR 0001).

## Adoption record

Approach: Adopt our recommended baseline (selected by the user: "use your recommended options").
Workflow selection: Default for matching tasks (my pick under that delegation; change on request).

| Practice | Disposition | Source | Scope and rationale |
|---|---|---|---|
| Shared workflow contract | Established | agent-engineering plugin | All phases; permissions and test-run limits unchanged |
| Layered resolver chain, layers 1-2 | Accepted | ADR 0001 | Fetching; evidence-based |
| WebView-login and official-API layers | Proposed | ADR 0001 | Opt-in, deferred; blocks nothing |
| Recorded fixtures + scheduled canary | Proposed | ADR 0001 | Add with first resolver code |
| Standards index with rule IDs | Proposed | none | Add when rules exist |
| Test-case ID catalog | Proposed | none | Contract requires stable IDs; mechanism not chosen |
| HLS handling | Pending | none | Blocks only video fallback work |
| Requirements owner / tracker | Pending | none | Blocks planning beyond single requests |
| Remote, license, CI | Pending | none | Blocks publication only |
