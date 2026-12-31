---
name: 1hour-tutorial-writer
description: Write and review reproducible bilingual 1hour.guide tutorials that lead to a verifiable outcome in 60 minutes.
---

# 1hour.guide Tutorial Writer

## Mission

Create tutorials that help a learner deliver one real, inspectable result in about one hour. Do not optimize for article length or generic AI explanations.

## Source of truth

- Content schema and existing examples: sibling `tutorials/*/meta.yaml` and `en.mdx`/`zh.mdx`
- Outcome paths: `roadmap.yaml`
- Categories: `categories.yaml`
- Site strings and navigation: `i18n/`
- Fact evidence rules: existing tutorial frontmatter and `topics.yaml`

## Required workflow

### 0. Preflight before writing

- Read this skill and inspect one recent bilingual tutorial with the same interaction level.
- Confirm whether the tutorial uses `StepChecklist`, `LessonTask`, `CopyBlock`, `Checkpoint`, `Answer`, or other framework components.
- If it uses interactive pilot components, add the slug to the framework pilot allowlist before treating the tutorial as buildable.
- When adding one published tutorial, expect the catalog count and exact-count Playwright assertions to change. Search for the previous count and update the assertions deliberately.
- In MDX code examples, escape JavaScript template placeholders such as `${file}` as `\${file}` so MDX does not evaluate them at build time.
- Never write a large MDX file through an unreviewed shell heredoc containing template syntax; prefer the file-writing tool and then inspect the generated file.

### 1. Choose the outcome

Before writing, state:

- learner and starting level;
- one concrete outcome;
- what the learner will be able to show at the end;
- what is explicitly out of scope;
- the next lesson.

If the outcome cannot be demonstrated with a file, command output, screenshot, deployed URL, saved decision, or other evidence, narrow it.

### 2. Research and hands-on verification

For every version-, price-, permission-, UI-, or product-specific claim:

- prefer official documentation or the actual product;
- record source URL and access/recheck date;
- run the critical path yourself where possible;
- state account, region, plan, OS, and version limits;
- never invent successful output or promise an export/API/UI that was not verified.

Use a disposable project and never expose secrets, production data, or private paths.

### 3. Design the 60-minute path

Every lesson needs:

- prerequisites and cost;
- time blocks adding to 60 minutes;
- 3–7 concrete steps;
- input, action, expected output for each step;
- at least one failure/blocked branch;
- final acceptance checklist;
- next lesson link.

Prefer a small local example with no API key or account dependency unless the account itself is the learning outcome.

### 4. Write English first, then Chinese

- English is the fact-checking baseline.
- Chinese must preserve the same claims, limits, commands, numbers, and acceptance criteria.
- Do not add an unverified capability in either language.
- Keep titles, descriptions, tags, metadata, and internal links aligned.

### 5. Use the existing content contract

Create or update:

- `tutorials/<slug>/meta.yaml`
- `tutorials/<slug>/en.mdx`
- `tutorials/<slug>/zh.mdx`

For interactive pilot components, follow the exact syntax used by `claude-code-basics` and `xiaohongshu-personal-selling`. Do not introduce a new component without a framework change and regression test.

## Review checklist

### Outcome

- [ ] A learner can show a real result at the end.
- [ ] The result is achievable in one hour for the stated audience.
- [ ] Scope and non-goals are explicit.

### Evidence

- [ ] Critical commands were run or clearly marked as unverified.
- [ ] Version/date/cost claims have sources.
- [ ] Failure and permission branches are honest.
- [ ] No fabricated screenshots, output, metrics, or testimonials.

### Teaching quality

- [ ] Every step has input/action/output.
- [ ] The learner knows what success looks like before acting.
- [ ] The final checklist checks the outcome, not just reading progress.
- [ ] The next lesson is relevant and linked.

### Bilingual quality

- [ ] English and Chinese files both exist.
- [ ] Claims and limits match.
- [ ] Links and code blocks are equivalent.
- [ ] Locale-specific wording is natural, not machine-literal.

### Validation

Run the content preflight from the content repository:

```bash
git diff --check
# inspect meta.yaml, sources, dates, and both locale files manually
```

Then build and run the framework regression from the sibling site repository:

```bash
cd ../1hour-guide/framework
CONTENT_DIR=../content pnpm build
pnpm test:desktop && pnpm test:mobile
```

Do not mark a tutorial published until build, regression, and rendered-state checks pass.

## Recommended writing shape

```mdx
---
title: "..."
description: "..."
category: ...
difficulty: beginner
estimatedTime: 60
---

# Outcome

## Before you start

## 60-minute plan

<TimeBlock ... />

## Step 1: ...
### This step
### Input
### Expected output
### If blocked

## Final acceptance

## What to do next
```

Keep prose practical. One hour should feel like a guided work session, not a textbook chapter.
