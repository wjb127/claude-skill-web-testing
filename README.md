# claude-skill-web-testing

> Part of [**claude-skills**](https://github.com/wjb127/claude-skills) — install everything with `/plugin marketplace add wjb127/claude-skills`

A [Claude Code](https://claude.com/claude-code) skill that generates and **actually runs** Unit + Integration + E2E tests for web projects — with a strong bias toward catching the failure modes that AI-generated tests usually miss.

> Generating tests is easy. Generating tests that **fail when the code is broken** is the hard part. This skill is opinionated about the second one.

## What it does

When you invoke `/test-web-code` inside a project, the skill:

1. **Analyzes the project** — detects framework (Next.js / Astro / Vite), router, auth, forms, API routes, payment flows.
2. **Identifies critical user flows** — signup, checkout, admin CRUD, payment, anything that loses money or trust when it breaks.
3. **Sets up the toolchain** — Vitest (unit/integration) + Playwright (E2E, both the library form and `@playwright/test` runner).
4. **Generates tests using Happy / Sad / Bad / Ugly variants** — not just the smiley-path "click button, see success" tests.
5. **Executes the tests against your production URL** (`BASE_URL` env), not just local dev — because "works on localhost" isn't E2E.
6. **Reports honestly** — including which assertions are weak, which flows are uncovered, and what would survive a mutation test.

## Why this exists

AI-generated tests have a well-documented failure pattern: they pass on the current code, but they also pass when you mutate the code. They assert that *something* rendered, not that the *right* thing rendered. They use `waitForTimeout(3000)` and call it a day. They mock the database so heavily the test no longer reflects reality.

This skill bakes in the following rules:

- `data-testid` selectors first, text selectors as a fallback, CSS selectors last
- **`waitForTimeout` is forbidden** — use `waitFor` / `expect.toBeVisible()` with proper conditions
- Each test must be **isolated** — no shared state, no test ordering dependencies
- **Production-first E2E** — `BASE_URL` defaults to production, local is opt-in
- Failures auto-capture `trace.zip` + screenshot + console log
- Auth via `storageState` (logged-in fixture), not by re-running login in every test
- Tests must include at least one Sad (validation failure), one Bad (unauthorized/forbidden), one Ugly (XSS/SQL injection/duplicate slug) variant per critical flow

## Installation

```bash
git clone https://github.com/wjb127/claude-skill-web-testing.git
mkdir -p ~/.claude/skills
cp -r claude-skill-web-testing ~/.claude/skills/test-web-code
```

Or symlink so updates flow through:

```bash
ln -s "$(pwd)/claude-skill-web-testing" ~/.claude/skills/test-web-code
```

Restart Claude Code, then in any project:

```
/test-web-code
```

## Usage

```
/test-web-code <optional: focus area or framework hint>
```

Examples:

```
/test-web-code focus on the admin CMS CRUD flow
/test-web-code Next.js App Router, payment via Toss
/test-web-code only generate E2E tests against https://staging.example.com
```

## What's inside the skill

See [`SKILL.md`](SKILL.md) for the full instruction set the agent follows, including:

- 7-step generation flow
- 8 forbidden practices (anti-patterns the skill refuses to emit)
- File structure conventions for `tests/unit/`, `tests/integration/`, `tests/e2e/`
- Template snippets for Happy / Sad / Bad / Ugly variants
- `playwright.config.ts` template tuned for production runs (retries, traces, parallelism)
- Honest reporting format — pass/fail counts, weak assertions, coverage gaps

## Companion skill

For tracking pixel / GA4 / Meta Pixel verification, see **[claude-skill-pixel-verification](https://github.com/wjb127/claude-skill-pixel-verification)**.

## License

MIT
