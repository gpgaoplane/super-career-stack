# super-career-stack — Claude Instructions

**Status:** scaffolding (2026-05-13). This file is a placeholder. It will be expanded after Brainstorm A (development framework) and Brainstorm B (architecture) lock in decisions.

## Project

Personal-SaaS-grade career-ops platform. From resume upload → identity generation → career-path recommendation → deep-research-driven company discovery → preference-driven filtering → ranked apply list → per-job tailored CV + cover letter + interview prep + chatbot.

**Owner:** Will (Xinyuan) Guo (`inquiry@dalamula.ai`). Will is the v1 primary user and tester; external users follow once the workflow is validated.

**Single-tenant v1.** Multi-tenant is a future migration, not a future rewrite — every data model gets `user_id` from day 1 so the migration is mechanical, not architectural.

**Chatbot-only v1.** Agentic action-taking is deferred; tool/function-calling support is wired in from day 1 so going agentic later is a "wire it up" change, not a rewrite.

## Backbone — sibling repo `../career ops/`

Patterns reused from `D:/Projects/career ops/` (sibling, separate git repo, do not modify from this side):

| Pattern | Source path |
|---------|-------------|
| V10 filter rules | `../career ops/scripts/lib/job-fit-rules.mjs` |
| JD section parser | `../career ops/scripts/lib/jd-sections.mjs` |
| CV PDF renderer | `../career ops/scripts/render-cv-pdf.mjs` |
| Production wire (exporter) | `../career ops/career-ops/export-jobs.mjs` |
| Knowledge bank model | `../career ops/context/knowledge bank/` |
| Multi-agent-collab framework | `../career ops/.collab/` |
| Will's profile (v1 user) | `../career ops/career-ops/config/profile.yml` + `../career ops/career-ops/modes/_profile.md` |
| Will's identity (v1 user KB) | `../career ops/context/knowledge bank/1_professional_identity/kb_will_identity.md` and siblings |

Copy patterns over with attribution headers when reusing. Do NOT git-submodule, do NOT git-worktree — one-way reuse, sibling-repo style.

## Behavioral Rules

Inherited globally from `~/.claude/CLAUDE.md` and `~/.claude/rules/behaviors.md`:

- Verification before completion — show test output, then claim
- Read before modify — no blind edits
- Minimal changes — only what was asked, no surrounding cleanup
- Atomic commits — one logical change, named files, no `git add -A`
- **Web research:** autonomous, no permission gate; state one-line intent
- **Proactive advice:** flag better options even when not asked; overrides default deference
- **Read whole prompt first** — scan to end, locate ask, then re-read top-to-bottom
- **Plan + lock down** before significant action — surface decisions, propose interpretation, confirm, then execute

Project-specific rules will be added below once Brainstorm A completes.

## Status References

- `docs/decisions/` — locked-in architecture and framework decisions (forthcoming from Brainstorm A + B)
- `docs/plans/` — implementation plans per phase (forthcoming)
- `docs/STATUS.md` — project status snapshot (forthcoming)

## Vision Origin

Full vision + 8-phase user journey + decision history captured in the sibling repo's session memory and `docs/STATUS.md`. This repo's first commits should not duplicate that — they should reference it.
