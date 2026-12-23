# 1 Hour Guide — Content Repository

Tutorial content for **[1hour.guide](https://1hour.guide)**.

> Learn anything in 1 hour. Hands-on tutorials, no fluff.

This is a **content-only** repository. The site framework lives separately at [tutorial-kit](../tutorial-kit/).

## Structure

```
1hour-guide-content/
├─ tutorials/                  # All tutorials
│  └─ <slug>/
│     ├─ meta.yaml             # Shared metadata (category, difficulty, etc.)
│     ├─ en.mdx                # English version
│     └─ zh.mdx                # Chinese version
├─ categories.yaml             # Category definitions (multilingual)
├─ site.yaml                   # Site-wide metadata
├─ i18n/                       # UI string translations
│  ├─ en.yaml
│  └─ zh.yaml
└─ README.md
```

## Tutorial Schema

### `meta.yaml`

```yaml
slug: python-basics
category: code              # one of: code, ai, design, business, web, mind
difficulty: beginner        # beginner, intermediate, advanced
duration: 60                # minutes (target: 60)
tags: [python, cli]
date: 2026-05-01
published: true
cover: /images/tutorials/python-basics.svg
author: zoe

translations:
  en: { status: published }   # published | draft | missing
  zh: { status: published }
```

### `<lang>.mdx`

```mdx
---
title: "1 Hour to Python Basics"
description: "Go from zero to..."
---

By the end of this hour...

## 🎯 What You'll Build

...

<TimeBlock start="0" end="10" title="Setup" />

<Checkpoint>
Question text
<Answer>Answer text</Answer>
</Checkpoint>

<NextStep slug="ai-chatbot" />
```

## Custom MDX Components

| Component | Usage |
|-----------|-------|
| `<TimeBlock start={0} end={10} title="..." />` | Time allocation marker |
| `<Checkpoint>...</Checkpoint>` | Self-test block |
| `<Answer>...</Answer>` | Collapsible answer (inside Checkpoint) |
| `<NextStep slug="..." />` | Recommend next tutorial |

## Writing Style

1. **Time-boxed**: every tutorial fits in 60 minutes
2. **Outcome-first**: lead with what you'll build
3. **Hands-on**: code first, theory second
4. **Checkpoints**: verify progress at each section
5. **Concise**: target 500–1500 words per tutorial

## Adding a New Tutorial

Every new tutorial must pass the fact-source gate before its topic can be marked `published`.

1. Add the pending topic to the deployment repository's `topics.yaml`, including the `fact_check` record below.
2. For a Chinese tutorial, admit only a documented real case (`real_case`) or a hands-on record (`hands_on`). Link the original case, or identify the private hands-on evidence and environment.
3. Add every verifiable price, version, shortcut, UI path/button, and feature claim to `claims[]`. Use official docs/pricing/setup pages first; a distributor such as Setapp can cross-check but not replace the official source.
4. After generation, copy `fact_check` unchanged into `meta.yaml` and make each `anchors.<lang>` an exact substring of that language's MDX. The existing publish scripts perform the merge and check it; never ask an LLM to invent or fill these sources.
5. Unsupported assertions must be removed or explicitly described as unverified. Price/version claims require a `review_after` date.
6. Create `tutorials/<slug>/` with `meta.yaml` and the language MDX files. Mark `translations.zh.status: draft` if no Chinese version is ready, then submit a PR.

```yaml
fact_check:
  reviewer: navigator
  reviewed_at: 2026-12-22
  coverage_complete: true  # Human confirmation that all five claim types are covered
  basis:
    type: real_case        # real_case | hands_on; required for Chinese content
    note: The original case documents the complete workflow.
    evidence: https://example.com/original-case  # Original URL, or private hands-on record path
  claims:
    - id: install-version
      type: version        # price | version | shortcut | ui | feature
      claim: The installation instructions name the tested CLI version.
      anchors:
        en: "Install Claude Code 2.1"
        zh: "安装 Claude Code 2.1"
      sources:
        - url: https://example.com/official-docs
          accessed_at: 2026-12-22
      review_after: 2027-01-22
```

The local gate is enforced by `auto-publish-next.sh` and `publish.sh`. It validates structure, URLs, dates, and exact text anchors; the reviewer remains responsible for source quality and complete claim coverage.

## Translation Workflow

1. English is the **source of truth**
2. Chinese translations follow when possible
3. Use `translations.<lang>.status: missing` if not yet translated
4. Tutorials with `status: missing` show a fallback notice on the localized page

## License

CC BY-SA 4.0 — feel free to share and adapt with attribution.
