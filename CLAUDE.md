# x-post-saver

Lightweight native Android app (Kotlin, Compose) that saves public X posts as text, image and video files.

For planning, implementation, verification and review, read the project workflow guide: [docs/agent-engineering.md](docs/agent-engineering.md).

For development tasks, use the installed agent-engineering skill matching the requested
outcome. Use `deliver-change` for full implementation; use the relevant phase skill for
narrower requests (`plan-change`, `implement-change`, `verify-change`, `review-change`,
`remediate-findings`, `publish-change`). Explicit task limits and project authorities
govern. Report a missing skill; this is not permission to install, commit, push or publish.

Scraping X is fragile and against X's terms for automated access: follow
[ADR 0001](docs/adr/0001-scraping-strategy.md); keep live requests few and polite.
