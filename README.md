# super-career-stack

Personal-SaaS-grade career-ops platform. Takes any user's resume + background and walks them end-to-end from self-discovery to landed offer.

**Status:** scaffolding — pre-brainstorm. Architecture and framework decisions land here in `docs/decisions/` once Brainstorm A (development framework) and Brainstorm B (architecture) complete.

## What this is

8-phase user journey:

1. **Identity Generation** — resume + background → per-user knowledge base
2. **Career Path Recommendation** — propose ranked tracks from KB
3. **Company Discovery** — deep-research-driven candidate company list
4. **Job Preferences** — natural-language conversation → machine-readable filters
5. **Scraping + Storage** — BM25 + dense semantic + relational
6. **Multi-Round Filtered Feedback** — sample → user rates → refine → repeat
7. **Scored Output** — ranked apply list with S/A/B/C bands
8. **Per-Job Ops** — tailored CV + cover letter + interview prep + chatbot

Single-tenant v1 (Will as primary user). Multi-tenant migration designed for, not built yet. Chatbot-only in v1; agentic actions deferred.

## Backbone — sibling repo `../career ops/`

V10 filter rules, scoring shape, knowledge-bank model, multi-agent-collab v0.4.3 framework, render-cv-pdf tool, vendored career-ops upstream — all live in `D:/Projects/career ops/`. Patterns from that repo seed this one.

| Pattern | Source path in sibling |
|---------|------------------------|
| V10 filter rules | `scripts/lib/job-fit-rules.mjs` |
| JD section parser | `scripts/lib/jd-sections.mjs` |
| CV PDF renderer | `scripts/render-cv-pdf.mjs` |
| Production wire | `career-ops/export-jobs.mjs` |
| Knowledge bank model | `context/knowledge bank/` |
| Multi-agent-collab framework | `.collab/` |

## License

TBD.
