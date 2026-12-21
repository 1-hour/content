# CLAUDE.md Starter Template Pack

> Companion download for [1 Hour to Claude Code](https://1hour.guide/en/tutorials/claude-code-basics/)
> Drop one of these into your project root as `CLAUDE.md`, run `/init` to let Claude Code enrich it, then edit the sections until they sound like *you*.

---

## Variant A — Small CLI / script project

```markdown
# Project: <name>

One line on what this thing does.

## Commands
- `npm run dev` — dev server / watcher
- `npm test` — run all tests
- `npm run build` — production build

## Conventions
- ESM only, no require()
- No new dependencies without asking first
- Errors must exit with code 1 and a human-readable message
- All user-facing output in English

## Known pitfalls
- <The one bug everyone hits in this repo — e.g. "env is inlined at build time; changing .env requires a rebuild">
```

## Variant B — Web app (Next.js / SPA)

```markdown
# Project: <name>

<What it is, who it's for. One or two lines.>

## Commands
- `pnpm dev` — dev server on :3000
- `pnpm test` — unit tests
- `pnpm build` — production build (static export)
- `npx wrangler deploy` — ship it

## Conventions
- TypeScript strict; no `any` in exported signatures
- Server components by default; add "use client" only when necessary
- Fetch calls use `cache: "no-store"` unless the route is cacheable by design
- Keep components under 200 lines; split instead of grow

## Style
- Copy tone: direct, no filler words
- UI text goes through the i18n helper, never hardcoded twice

## Known pitfalls
- <e.g. "the build inlines env vars — .env changes need a rebuild, dev restart is not enough">
- <e.g. "tests must run serially, parallel DB access deadlocks">
```

## Variant C — Library / package

```markdown
# <package name>

<One line: what problem it solves.>

## Commands
- `npm test` — full suite, must pass before any release
- `npm run lint` — eslint + prettier check
- `npm run release` — version bump + changelog + publish (maintainers only)

## Public API rules
- No breaking changes without a major version bump
- Every exported function has a doc comment with one runnable example
- Deprecations get a `@deprecated` tag and a migration note, stay for at least one minor

## Conventions
- <your rules here>
```

---

## How to make it yours (10-minute checklist)

```
□ Pick one variant, delete the other two
□ Run /init inside Claude Code and merge what it generated with your variant
□ Fill every <placeholder> — especially Known pitfalls (highest signal per line)
□ Delete any rule you don't personally enforce — rules nobody checks teach the model to ignore rules
□ Add one "what this project is NOT" line (scope control is the cheapest quality win)
□ Re-run a small task and watch whether it follows your rules unprompted
```

## Field notes

- **Rules nobody enforces teach the model to ignore rules.** Five enforced rules beat thirty aspirational ones.
- **Known pitfalls is the highest-ROI section** — it encodes failure you already paid for.
- Keep CLAUDE.md in git. Review it monthly like you'd review a lint config.
- Headless mode (`claude -p`) reads CLAUDE.md too — conventions apply to your scripts, not just interactive sessions.
